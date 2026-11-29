# HSM Hands-On: SoftHSM2

A step-by-step guide to working with an HSM through the PKCS#11 interface using SoftHSM2. It assumes you have read the foundational material in [What Is an HSM?](01_what_is_an_hsm.md) and the practical context in [HSM in Practice](02_hsm_in_practice.md).

## Why SoftHSM2?

Hardware HSMs are expensive — the cheapest USB option ([Nitrokey HSM 2](https://shop.nitrokey.com/shop/nkhs2-nitrokey-hsm-2-7)) costs €109, and a [YubiHSM 2](https://www.yubico.com/product/yubihsm-2/) is $650. For a homelab, that is a significant investment just to learn the PKCS#11 workflow.

[SoftHSM2](https://github.com/opendnssec/SoftHSMv2) is a free, open-source software implementation of the PKCS#11 interface. It exposes the **same API** as a hardware HSM, so the core workflow — initialize a token, generate keys, sign data — is the same. In practice, hardware HSMs may differ in supported mechanisms, key attributes, authentication requirements, and initialization procedures, but the PKCS#11 concepts and commands you learn here transfer directly.

|                       | SoftHSM2    | Hardware HSM (Nitrokey, YubiHSM 2, etc.) |
|-----------------------|-------------|---|
| **Cost**              | Free        | €109 – $60,000+ |
| **PKCS#11 interface** | ✓ Same API | ✓ Same API |
| **Key generation**    | ✓ `pkcs11-tool --keypairgen` | ✓ `pkcs11-tool --keypairgen` |
| **OpenSSL signing**   | ✓ Same PKCS#11 URI syntax | ✓ Same PKCS#11 URI syntax |
| **Hardware key protection**        | ✗ Keys are encrypted files on disk (no hardware boundary) | ✓ Keys never leave the hardware |
| **Tamper resistance** | ✗ None    | ✓ Physical protection |
| **Production use**    | ✗ No      | ✓ Yes |

When you are ready to move to hardware, you swap the PKCS#11 module path. The core workflow stays the same, though you may need to adjust token initialization steps, PIN policies, or mechanism names to match your vendor's implementation.

<img src="../pics/software-HSM.png" alt="segment" width="650">

> **⚠ Important:** SoftHSM2 provides **no hardware security boundary**. Private keys are stored as files on your filesystem. SoftHSM2 does encrypt sensitive object attributes using a key derived from the token PIN, but there is no tamper-resistant hardware enforcing access — an attacker with file system access can copy the token directory and attempt offline attacks. It is suitable for **learning, development, and testing** — not for protecting production keys.


## What This Guide Covers

This guide walks through the core PKCS#11 operations you would perform with any HSM:

1. **Token initialization** — create a logical container for keys and set up PINs
2. **Key generation** — generate RSA and ECC key pairs inside the token
3. **Signing and verification** — sign data with a token-held private key and verify the signature with the public key
4. **OpenSSL integration** — use the token as a key store for OpenSSL signing and certificate generation
5. **Secure Boot signing** — sign a PE binary using a token-held key
6. **Key and token management** — delete individual keys, reset tokens, and inspect storage

By the end, you will have hands-on experience with the same PKCS#11 workflow used in production HSM deployments.


## Installing SoftHSM2

The commands in this guide were tested on **Ubuntu 26.04 LTS** with **OpenSSL 3.5**.

```bash
sudo apt update
sudo apt install softhsm2 opensc gnutls-bin p11-kit
```

| Component | What it does |
|-----------|-------------|
| **`softhsm2`** | The software HSM — provides the PKCS#11 module (`libsofthsm2.so`) and the `softhsm2-util` administration tool |
| **`opensc`** | Provides `pkcs11-tool` — the standard command-line tool for working with any PKCS#11 token |
| **`gnutls-bin`** | Provides `p11tool` — useful for discovering PKCS#11 token URIs |
| **`p11-kit`** | PKCS#11 module registry — helps applications find installed PKCS#11 modules automatically |

### Configure SoftHSM2

SoftHSM2 needs a configuration file and a token storage directory. On some systems these exist after installation; on others you must create them. Check whether a configuration is already in place:

```bash
softhsm2-util --show-slots 2>&1 | head -3
```

If you see `ERROR: Could not load the SoftHSM configuration`, create the config:

```bash
mkdir -p ~/.config/softhsm2/tokens

cat > ~/.config/softhsm2/softhsm2.conf << EOF
directories.tokendir = $HOME/.config/softhsm2/tokens
objectstore.backend = file
log.level = INFO
EOF

export SOFTHSM2_CONF=~/.config/softhsm2/softhsm2.conf
```

> **Note:** Add the `export SOFTHSM2_CONF=...` line to your `~/.bashrc` so it persists across sessions.

If the configuration already exists (typically at `/etc/softhsm/softhsm2.conf`), you can skip this step.

### Locate the PKCS#11 Module

```bash
find /usr/lib -name "libsofthsm2.so" 2>/dev/null
```

Common paths:
- **Debian/Ubuntu:** `/usr/lib/softhsm/libsofthsm2.so`
- **Alternative:** `/usr/lib/x86_64-linux-gnu/softhsm/libsofthsm2.so`

Set a shell variable for convenience (used throughout this guide):

```bash
export PKCS11_MODULE=$(find /usr/lib -name "libsofthsm2.so" 2>/dev/null | head -1)
echo "PKCS#11 module: $PKCS11_MODULE"
```


## Initializing a Token

A PKCS#11 token is a logical container for keys and certificates. SoftHSM2 stores each token as a directory of files. Before generating keys, you must initialize at least one token.

### Create a Token

```bash
softhsm2-util --init-token --slot 0 --label "HSM" --pin 1234 --so-pin 5678
```

| Parameter | Value | Purpose |
|-----------|-------|---------|
| `--slot` | `0` | Use the first available slot |
| `--label` | `"HSM"` | Human-readable name for the token (used in PKCS#11 URIs) |
| `--pin` | `1234` | User PIN — required for signing and key access |
| `--so-pin` | `5678` | Security Officer PIN — for administrative operations (re-initialization, PIN reset) |

Expected output:

```
The token has been initialized and is reassigned to slot ...
```

> **Note:** In a real HSM, the User PIN and SO-PIN protect access to the hardware. In SoftHSM2, they protect access to the token files.

### Verify the Token

```bash
pkcs11-tool --module $PKCS11_MODULE --list-slots
```

Expected output:

```
Available slots:
Slot 0 (0x...): SoftHSM slot ID 0x...
  token label        : HSM
  token manufacturer : SoftHSM project
  ...
```

The token label `HSM` is what you will use in PKCS#11 URIs throughout this guide.


## Generating Keys

With the token initialized, you can generate cryptographic keys inside the token.

### RSA-2048 Key Pair

```bash
pkcs11-tool --module $PKCS11_MODULE \
  --login --pin 1234 \
  --keypairgen --key-type rsa:2048 \
  --id 01 --label "signing-key-rsa"
```

Expected output:

```
Key pair generated:
Private Key Object; RSA
  label:      signing-key-rsa
  ID:         01
  ...
Public Key Object; RSA 2048 bits
  label:      signing-key-rsa
  ID:         01
  ...
```

| Argument       | Value               | Meaning |
|----------------|---------------------|---------|
| `--keypairgen` |                     | Generate a new key pair (private + public) |
| `--key-type`   | `rsa:2048`          | RSA 2048-bit key pair |
| `--id`         | `01`                | Hex ID for the key (used to reference it in PKCS#11 URIs) |
| `--label`      | `"signing-key-rsa"` | Human-readable name |

### ECC P-256 Key Pair

For use cases that prefer elliptic-curve cryptography (smaller signatures, faster operations):

```bash
pkcs11-tool --module $PKCS11_MODULE \
  --login --pin 1234 \
  --keypairgen --key-type EC:prime256v1 \
  --id 02 --label "signing-key-ecc"
```

> **Note:** `prime256v1` is the OpenSSL name for the NIST P-256 curve (also called `secp256r1`). All three names refer to the same curve.

Expected output:

```
Key pair generated:
Private Key Object; EC
  label:      signing-key-ecc
  ID:         02
  ...
Public Key Object; EC  EC_POINT 256 bits
  label:      signing-key-ecc
  ID:         02
  ...
```

### Listing All Objects

```bash
pkcs11-tool --module $PKCS11_MODULE \
  --login --pin 1234 \
  --list-objects
```

Expected output (showing all four objects — two key pairs):

```
Private Key Object; RSA
  label:      signing-key-rsa
  ID:         01
  Usage:      decrypt, sign, signRecover, unwrap
  Access:     sensitive, always sensitive, never extractable, local
...
Private Key Object; EC
  label:      signing-key-ecc
  ID:         02
  Usage:      decrypt, sign, signRecover, unwrap, derive
  Access:     sensitive, always sensitive, never extractable, local
...
Public Key Object; RSA 2048 bits
  label:      signing-key-rsa
  ID:         01
  Usage:      encrypt, verify, verifyRecover, wrap
...
Public Key Object; EC  EC_POINT 256 bits
  label:      signing-key-ecc
  ID:         02
  Usage:      encrypt, verify, verifyRecover, wrap, derive
...
```

> **Note:** Private keys generated in SoftHSM2 show `Access: sensitive, always sensitive, never extractable, local` — the same attributes you would see on a hardware HSM. The difference is enforcement: on a hardware HSM, `never extractable` is backed by a physical security boundary that prevents key extraction. In SoftHSM2, the attributes are set correctly and sensitive attributes are encrypted on disk using a PIN-derived key, but there is no hardware boundary — an attacker with access to the token files can attempt offline recovery.

### Extracting the Public Key

The public key is not sensitive — you need it to verify signatures or enroll in firmware:

```bash
pkcs11-tool --module $PKCS11_MODULE \
  --login --pin 1234 \
  --read-object --type pubkey --id 01 \
  --output-file signing-key-rsa.pub.der
```

Convert from DER to PEM format. DER is a compact binary encoding; PEM is the same data wrapped in Base64 with header/footer lines (`-----BEGIN PUBLIC KEY-----`). Most command-line tools (OpenSSL, `curl`, etc.) expect PEM.

```bash
# For RSA keys:
openssl rsa -pubin -inform DER -in signing-key-rsa.pub.der \
  -outform PEM -out signing-key-rsa.pub.pem

# For ECC keys (use 'openssl ec' instead of 'openssl rsa'):
# openssl ec -pubin -inform DER -in signing-key-ecc.pub.der \
#   -outform PEM -out signing-key-ecc.pub.pem
```


## Signing and Verifying

### Sign with pkcs11-tool

```bash
# Create a test file
echo "hello world" > data.bin

# Sign using the RSA key (ID 01)
pkcs11-tool --module $PKCS11_MODULE \
  --login --pin 1234 \
  --sign --mechanism SHA256-RSA-PKCS \
  --id 01 \
  --input-file data.bin \
  --output-file signature.bin

echo "Signature created: signature.bin"
```

### Verify the Signature

```bash
openssl dgst -sha256 \
  -verify signing-key-rsa.pub.pem \
  -signature signature.bin \
  data.bin
```

Expected output:

```
Verified OK
```


## OpenSSL Integration

Normally, when you sign with OpenSSL, it reads a private key file from disk and performs the cryptographic operation using the local CPU. The key exists in memory as plaintext during the operation.

With a PKCS#11 token, OpenSSL **delegates** the operation to the token instead. But OpenSSL does not speak PKCS#11 natively — it needs a **bridge** component that translates between its own API and the PKCS#11 interface. The bridge you use depends on your OpenSSL version:

| OpenSSL version   | Bridge component | Status |
|-------------------|------------------|--------|
| OpenSSL 3.x       | PKCS#11 Provider (`pkcs11-provider`) | **Recommended** |
| OpenSSL 3.x       | PKCS#11 Engine (`libp11`) | Legacy, deprecated |
| OpenSSL 1.0 / 1.1 | PKCS#11 Engine (`libp11`) | Only option for older systems |

This guide uses the **PKCS#11 Provider** (OpenSSL 3.x). With it, OpenSSL sends the data to be signed into SoftHSM2, which performs the signing internally and returns only the signature. OpenSSL never loads the private key into its own memory — it only holds a reference (the PKCS#11 URI) that points to the key inside the token.

### Setup (pkcs11-provider)

```bash
sudo apt install pkcs11-provider
```

Sign a file:

```bash
openssl dgst -sha256 \
  -provider pkcs11 -provider default \
  -sign "pkcs11:token=HSM;id=%01;type=private?pin-value=1234" \
  -out signature.bin \
  data.bin
```

The `-provider pkcs11` flag tells OpenSSL to load the PKCS#11 provider, and `-provider default` keeps the built-in algorithms (SHA-256, etc.) available. Without both, the command will fail.

The string passed to `-sign` is a **PKCS#11 URI** — a standard way to reference objects inside a PKCS#11 token ([RFC 7512](https://datatracker.ietf.org/doc/html/rfc7512)). The parts of the URI:

| Component | Value | Meaning |
|-----------|-------|---------|
| `token=HSM` | Token label | Matches the `--label` you set during initialization |
| `id=%01` | Key ID (hex-encoded) | Matches the `--id 01` used during key generation (`%01` is the percent-encoded form) |
| `type=private` | Object type | Selects the private key (not the public key) |
| `?pin-value=1234` | User PIN (query attribute) | Authenticates the session. The `?` separates path attributes (above) from query attributes per [RFC 7512](https://datatracker.ietf.org/doc/html/rfc7512) |

> **Note:** Embedding the PIN in the URI is convenient for testing but insecure for production. Use `pin-source=` (pointing to a file) or an environment variable instead.

### Generating a Self-Signed Certificate

For use cases that require a certificate (e.g. Secure Boot `db` enrollment):

```bash
openssl req -new -x509 \
  -provider pkcs11 -provider default \
  -key "pkcs11:token=HSM;id=%01;type=private?pin-value=1234" \
  -out signing-key-rsa.crt \
  -days 3650 \
  -subj "/CN=My Signing Key/"
```

The certificate file (`signing-key-rsa.crt`) contains only the public key and metadata — it is safe to distribute.


## Signing a PE Binary (Secure Boot)

If you are working with [UEFI Secure Boot](https://github.com/ManiAm/secure-boot/blob/master/docs/01_secure_boot.md), you can sign PE binaries (kernels, bootloaders) using the key stored in SoftHSM2:

```bash
sbsign --key "pkcs11:token=HSM;id=%01;type=private?pin-value=1234" \
       --cert signing-key-rsa.crt \
       --output vmlinuz.signed \
       vmlinuz
```

Verify:

```bash
sbverify --cert signing-key-rsa.crt vmlinuz.signed
```

```
Signature verification OK
```

> **Note:** `sbsign` (from the `sbsigntool` package) must be built with PKCS#11 support. If your version does not support PKCS#11 URIs, sign with `openssl` and attach the signature to the PE binary manually.


## Deleting Keys

To remove individual keys from the token, delete both the private and public key objects by their ID:

```bash
pkcs11-tool --module $PKCS11_MODULE \
  --login --pin 1234 \
  --delete-object --type privkey --id 01

pkcs11-tool --module $PKCS11_MODULE \
  --login --pin 1234 \
  --delete-object --type pubkey --id 01
```

Verify the keys are gone:

```bash
pkcs11-tool --module $PKCS11_MODULE --login --pin 1234 --list-objects
```


## Resetting a Token

If you want to start over, you have two options:

**Option A — Delete the token entirely:**

```bash
softhsm2-util --delete-token --token "HSM"
```

This removes the token and all its contents. You would need to create a new token with `--init-token` before generating keys again.

**Option B — Re-initialize the token in place:**

```bash
softhsm2-util --init-token --slot 0 --label "HSM" --pin 1234 --so-pin 5678
```

This wipes all keys and objects but keeps the token ready for immediate use with the same label and new PINs.


## Token Storage Location

SoftHSM2 stores token data in the directory specified by `directories.tokendir` in the configuration file. To find the location:

```bash
# Show the config file path and token directory
echo "Config: ${SOFTHSM2_CONF:-/etc/softhsm/softhsm2.conf}"
cat "${SOFTHSM2_CONF:-/etc/softhsm/softhsm2.conf}" | grep tokendir
```

Common locations:
- **System-wide install:** `/var/lib/softhsm/tokens/`
- **Per-user config (as set up in this guide):** `~/.config/softhsm2/tokens/`

Each token is stored as a directory containing serialized key objects.


## References

- [SoftHSM2](https://github.com/opendnssec/SoftHSMv2) — source code and documentation
- [OpenSC](https://github.com/OpenSC/OpenSC) — PKCS#11 middleware and `pkcs11-tool`
- [pkcs11-provider](https://github.com/latchset/pkcs11-provider) — OpenSSL 3 provider for PKCS#11 tokens
- [p11-kit](https://p11-glue.github.io/p11-glue/p11-kit.html) — PKCS#11 module registry and proxy

---

[← Previous: Platform Integrity Keys](03_hsm_platform_integrity_keys.md) · [Next: Signing Service →](05_signing_service.md)
