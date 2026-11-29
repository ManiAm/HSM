# Hardware Security Module (HSM)

What Hardware Security Modules are, how they work, and how to use them to protect cryptographic keys.

## Concepts

| # | Document | Description |
|---|----------|-------------|
| 1 | [What Is an HSM?](docs/01_what_is_an_hsm.md) | Internal components (processor, OS, crypto engines, key storage, tamper protection), communication (transport, encrypted sessions, PKCS#11), and access control |
| 2 | [HSM in Practice](docs/02_hsm_in_practice.md) | FIPS 140 certification, HSM form factors, real-world use cases, key ceremonies, and TPM vs. HSM comparison |
| 3 | [Platform Integrity Keys](docs/03_hsm_platform_integrity_keys.md) | Every key in the platform integrity chain — from CPU microcode signing through Secure Boot, dm-verity, IMA, and TPM attestation — and where an HSM protects each one |

## Hands-On

| # | Document | Description |
|---|----------|-------------|
| 4 | [HSM Hands-On](docs/04_hsm_hands_on.md) | SoftHSM2 guide — token initialization, key generation, PKCS#11 signing and verification, OpenSSL integration, and certificate creation |
| 5 | [Signing Service](docs/05_signing_service.md) | Building a signing service with Python and `python-pkcs11` — cryptography as a service backed by an HSM |
