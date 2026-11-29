# Signing Service

When many applications need signing or encryption, it makes more sense to put a **dedicated service** in front of the HSM rather than having each application integrate with PKCS#11 directly. Applications send simple API requests ("sign this data") over HTTP; the service handles all PKCS#11 details internally. The clients never load a PKCS#11 library, never know a PIN, and never deal with HSM-specific setup. This centralizes key management, access control, and audit logging in one place.

```
  App A ──┐
  App B ──┼── HTTPS ──▶  Signing Service  ── PKCS#11 ──▶ HSM
  App C ──┘
```

This pattern is widely used in production. Here are three services that implement it at scale:

| Service | How it works |
|---|---|
| **[Google Cloud KMS](https://cloud.google.com/security/key-management-deep-dive)** | Apps call a REST API for signing, encryption, and decryption. Keys can be software-backed or HSM-backed depending on the chosen [protection level](https://cloud.google.com/kms/docs/protection-levels) |
| **[HashiCorp Vault Transit](https://developer.hashicorp.com/vault/docs/secrets/transit)** | Apps call `POST /v1/transit/sign/:key` (also supports encrypt/decrypt). By default Vault manages keys in software; HSM-backed keys require [Enterprise with Managed Keys](https://developer.hashicorp.com/vault/docs/enterprise/managed-keys/transit-secret-engine) |
| **[Keyfactor Signum](https://www.keyfactor.com/products/signum/)** | Build servers use agents that talk to a central signing service backed by FIPS HSMs |


## Building a Signing Service

There are several ways an application can reach the PKCS#11 API:

<img src="../pics/deployment.png" alt="Different ways applications reach the PKCS#11 API — CLI tools, OpenSSL bridge, direct PKCS#11, and Python libraries" width="800">

This guide takes the rightmost path — a Python application built with [FastAPI](https://fastapi.tiangolo.com/) and [`python-pkcs11`](https://python-pkcs11.readthedocs.io/), backed by SoftHSM2 so you can follow along without hardware. A client sends data to a REST endpoint and gets back a **digital signature** — created with a private RSA key held inside the token. The client can later verify the signature using the matching public key, without needing access to the HSM at all.

From the client's perspective, the interaction is simple: one HTTP request in, one JSON response out. But look at what happens under the hood — the diagram below shows every internal step: acquiring a thread lock, finding the token, opening and authenticating a PKCS#11 session, locating the key, calling `C_SignInit` + `C_Sign` inside SoftHSM2, and then tearing everything down. This complexity is exactly why the service pattern is useful — the client app never has to deal with any of it.

<img src="../pics/signing-service.png" alt="Sequence diagram showing the full internal flow: Client App → FastAPI → python-pkcs11 → SoftHSM2" width="900">

> **⚠ Lab only:** This example intentionally omits authentication, authorization, TLS, audit logging, rate limiting, request-size limits, and key lifecycle management. A production signing service should also enforce signing policies — not every authorized client should be able to sign arbitrary data with every available key. Do not expose it to untrusted clients — anyone who can reach the endpoint can obtain signatures (a [signing oracle](https://en.wikipedia.org/wiki/Oracle_attack)).

### Prerequisites

This example uses the `signing-key-rsa` key (ID `01`) generated in [the hands-on guide](04_hsm_hands_on.md#rsa-2048-key-pair). Make sure that key exists in your `HSM` token and that you have [extracted the public key](04_hsm_hands_on.md#extracting-the-public-key) to `signing-key-rsa.pub.pem` — you will need it for verification.

```bash
sudo apt install python3-venv   # may be needed on a clean Ubuntu install

# Virtual environment (strongly recommended — Ubuntu's externally managed
# Python restricts system-wide pip installs)
python3 -m venv .venv
source .venv/bin/activate
pip install fastapi uvicorn python-pkcs11
```

### Application (`signing_service.py`)

```python
import base64
import threading

import pkcs11
from pkcs11 import Mechanism, ObjectClass, KeyType
from pkcs11.exceptions import NoSuchKey, MultipleObjectsReturned
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel

PKCS11_LIB    = "/usr/lib/softhsm/libsofthsm2.so"
TOKEN_LABEL   = "HSM"
USER_PIN      = "1234"
KEY_LABEL     = "signing-key-rsa"

app = FastAPI()
lib = pkcs11.lib(PKCS11_LIB)
hsm_lock = threading.Lock()


class SignRequest(BaseModel):
    data: str          # base64-encoded bytes to sign


class SignResponse(BaseModel):
    signature: str     # base64-encoded signature


@app.post("/sign", response_model=SignResponse)
def sign(req: SignRequest):
    try:
        payload = base64.b64decode(req.data, validate=True)
    except Exception:
        raise HTTPException(400, "Invalid base64 in 'data' field")

    with hsm_lock:
        token = lib.get_token(token_label=TOKEN_LABEL)

        with token.open(user_pin=USER_PIN) as session:
            try:
                key = session.get_key(
                    object_class=ObjectClass.PRIVATE_KEY,
                    key_type=KeyType.RSA,
                    label=KEY_LABEL,
                )
            except NoSuchKey:
                raise HTTPException(500, f"Signing key '{KEY_LABEL}' not found")
            except MultipleObjectsReturned:
                raise HTTPException(500, f"Ambiguous signing key '{KEY_LABEL}'")

            signature = key.sign(payload, mechanism=Mechanism.SHA256_RSA_PKCS)
            return SignResponse(signature=base64.b64encode(signature).decode())
```

> **Why the `hsm_lock`?** FastAPI runs synchronous endpoint functions in a **thread pool** (a group of worker threads that handle requests concurrently). PKCS#11 login state is shared across all sessions that an application has with the same token — if two threads try to open and authenticate sessions simultaneously, the second gets `CKR_USER_ALREADY_LOGGED_IN`. Logging out through one session can also affect other sessions in the same process. The lock serializes session creation, authentication, signing, and cleanup so only one thread accesses the token at a time. This is fine for a single-worker lab; a production service would use a persistent session pool with coordinated login management.
>
> **Why `get_key()` instead of `get_objects()`?** The `get_objects()` method returns a generator. If you call `key.sign()` while the generator is still open, PKCS#11 may reject it because a search operation is still active. `get_key()` finishes the search first, then returns the key — avoiding this conflict.
>
> **Why HTTP 500 for missing keys?** A missing or ambiguous signing key is a server configuration problem — the client did not cause it and cannot fix it. HTTP 404 would imply a missing client-requested resource.

### Run

```bash
uvicorn signing_service:app --host 127.0.0.1 --port 8000
```

### Test

```bash
# Encode test data
DATA=$(echo -n "hello world" | base64)

# Request a signature
RESPONSE=$(curl -s -X POST http://127.0.0.1:8000/sign \
  -H "Content-Type: application/json" \
  -d "{\"data\": \"$DATA\"}")

echo "$RESPONSE" | python3 -m json.tool
```

```json
{
    "signature": "RKXC7bGFka0p... (illustrative — 344 characters for RSA-2048)"
}
```

### Verify

Use the public key extracted in [the hands-on guide](04_hsm_hands_on.md#extracting-the-public-key):

```bash
# Decode the signature from the JSON response
echo "$RESPONSE" | python3 -c \
  "import sys, json, base64
sig = json.load(sys.stdin)['signature']
sys.stdout.buffer.write(base64.b64decode(sig))" > signature.bin

# Verify with OpenSSL
echo -n "hello world" | openssl dgst -sha256 \
  -verify signing-key-rsa.pub.pem \
  -signature signature.bin
```

```
Verified OK
```

### What about key security?

The application accesses the private key through an opaque PKCS#11 key reference — the application code itself never loads the raw private key. With a **hardware HSM** where the key is configured as non-extractable (`CKA_SENSITIVE=true`, `CKA_EXTRACTABLE=false`), the raw key remains inside the HSM's security boundary. If the service is compromised, an attacker can abuse its authorized session to request signatures, but cannot ordinarily extract the raw private key through the PKCS#11 interface.

With **SoftHSM2**, however, there is no hardware boundary — cryptographic operations execute within the host process, and raw key material can exist in that process's memory during signing. SoftHSM2 is suitable for development and testing, but it does not provide the key isolation, tamper protection, or certification that a hardware HSM delivers (see [Why SoftHSM2?](04_hsm_hands_on.md#why-softhsm2) for a detailed comparison).

To migrate to a hardware HSM, change `PKCS11_LIB` to the hardware vendor's module path and adjust token initialization, PIN policies, supported mechanisms, and authentication — the signing logic stays largely the same. You may also want to switch from PKCS#1 v1.5 to RSA-PSS (`Mechanism.SHA256_RSA_PKCS_PSS`), which is generally preferred for newly designed signature protocols.


## References

- [SoftHSM2](https://github.com/opendnssec/SoftHSMv2) — source code and documentation
- [python-pkcs11](https://python-pkcs11.readthedocs.io/) — Python high-level PKCS#11 wrapper
- [HashiCorp Vault Transit](https://developer.hashicorp.com/vault/docs/secrets/transit) — cryptography as a service with HSM-backed keys
- [Google Cloud KMS](https://cloud.google.com/security/key-management-deep-dive) — cloud-managed HSM key operations

---

[← Previous: HSM Hands-On](04_hsm_hands_on.md)
