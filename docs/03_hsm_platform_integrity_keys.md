# HSM and Platform Integrity — The Complete Key Map

An HSM protects cryptographic keys by ensuring private keys never leave the hardware boundary. But *which* keys? A modern platform — from the CPU silicon through the running operating system — can involve a dozen or more distinct cryptographic keys, each serving a different purpose at a different layer. This document maps **every key in the platform integrity chain** and shows where an HSM fits at each layer.

> **Prerequisites:** This document assumes familiarity with:
>
> - [HSM fundamentals](01_what_is_an_hsm.md)
> - [HSM use cases](02_hsm_in_practice.md#hsm-use-cases)
>
> And the platforms they protect:
>
> - [UEFI Secure Boot](https://github.com/ManiAm/secure-boot/blob/master/docs/01_secure_boot.md)
> - [Linux Runtime Integrity](https://github.com/ManiAm/linux-runtime-integrity)
> - [TPM](https://github.com/ManiAm/TPM/blob/master/docs/02-TPM-internals.md)
> - [Secure Device Provisioning](https://github.com/ManiAm/secure-device-provisioning/blob/master/docs/01_overview.md)

## The Big Picture

Every key in the platform integrity chain falls into one of these layers, executed in order:

<img src="../pics/platform-integrity.png" alt="segment" width="350">

The rest of this document breaks down each key layer by layer, with a summary table at the top of each section followed by detailed descriptions.

## Layer-by-Layer Breakdown

### Layer 0 — Hardware Root of Trust

> **Full documentation:** [Hardware Root of Trust](https://github.com/ManiAm/secure-boot/blob/master/docs/01_secure_boot.md#hardware-root-of-trust)

The hardware root of trust is the only layer where the **public key hash** (not the full public key) is permanently stored in silicon. The private key must be generated and stored in an HSM — if it is ever exposed, every platform with that hash in its fuses is permanently compromised, with no recovery path.

| Key Name | Algorithm | Private Key Location | HSM Role |
|---|---|---|---|
| OEM Root Key | RSA-2048/3072 (Intel) or RSA-4096 (AMD) | **Offline HSM** (air-gapped, key-ceremony only) | HSM generates and stores; key never leaves |
| Firmware Signing Key (BPM/IBB — Boot Policy Manifest / Initial Boot Block) | RSA-2048/3072 (Intel) or RSA-2048+ (AMD) | **Online HSM** (build-pipeline access) | HSM signs every firmware build |

**OEM Root Key**

This is the most critical key in the entire platform. Its hash is burned into the CPU's one-time-programmable (OTP) fuses during manufacturing. Once fused, the hash cannot be changed — ever.

| Property | Detail |
|---|---|
| **What it signs** | The Key Manifest (Intel Boot Guard) or firmware trust module (AMD PSB) |
| **Where the private key lives** | Offline, air-gapped HSM — accessed only during formal key ceremonies |
| **Where the public key hash lives** | OTP fuses in the CPU (Intel FPF registers in PCH, or AMD PSP fuses) |
| **What happens if it is lost** | Every CPU with that fused hash becomes unable to boot new firmware — a fleet-scrap event |
| **What happens if it is compromised** | An attacker can sign firmware that any fused CPU will trust — no revocation is possible |
| **HSM requirement** | Non-negotiable — this key must never exist outside an HSM |

> **Why an offline HSM?** This key is used only when creating or rotating the Key Manifest. It is not needed for day-to-day firmware builds. Keeping it offline (powered off, in a vault) minimizes the attack surface to physical access during key ceremonies.

> **Algorithm note:** Intel Boot Guard supports RSA-2048 (≤10th gen) and RSA-3072 (11th gen+); RSA-4096 is not supported. AMD PSB supports RSA-4096 for the OEM root key and uses RSASSA-PSS with SHA-384 as the signature scheme.

**Firmware Signing Key (BPM/IBB)**

The day-to-day firmware build signing key. The OEM Root Key delegates trust to this key via the Key Manifest (Intel) or the firmware trust module (AMD). If this key is compromised, it can be rotated by re-signing the Key Manifest with the OEM Root Key — without touching the fuses.

| Property | Detail |
|---|---|
| **What it signs** | Each firmware build (Boot Policy Manifest hashes, Initial Boot Block) |
| **Where the private key lives** | Online HSM accessible to the build pipeline |
| **Where the public key lives** | Inside the Key Manifest on the SPI flash (delegated by OEM Root Key) |
| **Rotation** | Re-sign the Key Manifest with the OEM Root Key; deploy updated firmware |
| **Anti-rollback** | Security Version Number (SVN) in the Key Manifest; fused minimum SVN prevents rollback |

### Layer 1 — UEFI Secure Boot

> **Full documentation:** [UEFI Secure Boot](https://github.com/ManiAm/secure-boot/blob/master/docs/01_secure_boot.md)

UEFI Secure Boot uses a three-level key hierarchy stored in authenticated NVRAM (Non-Volatile RAM) variables — firmware storage that can only be modified by presenting a valid signature from an authorized key. Each level delegates authority to the next:

| Key Name | Algorithm | Private Key Location | HSM Role |
|---|---|---|---|
| Platform Key (PK) | RSA-2048+ | **Offline HSM** | HSM generates; used only during key enrollment or rotation |
| Key Exchange Key (KEK) | RSA-2048+ | **HSM** (online or offline) | HSM signs db/dbx update payloads |
| db Signing Key | RSA-2048+ | **Online HSM** (build pipeline) | HSM signs every EFI artifact during build |

```
PK (Platform Key)
 │  Controls who can modify KEK
 ▼
KEK (Key Exchange Key)
 │  Authorizes updates to db and dbx
 ▼
db / dbx (Signature Databases)
    db  = trusted signing certs/hashes → allow boot
    dbx = revoked signing certs/hashes → deny boot
```

**Platform Key (PK)**

| Property | Detail |
|---|---|
| **What it controls** | The entire Secure Boot configuration — who is in KEK |
| **Where the private key lives** | Offline HSM — used only for KEK enrollment or PK rotation |
| **Where the public key lives** | Firmware NVRAM (`PK` authenticated variable) |
| **Who holds it** | The platform owner (OEM, enterprise, or individual taking [custom ownership](https://github.com/ManiAm/secure-boot/blob/master/docs/02_secure_boot_in_practice.md#custom-secure-boot-taking-ownership)) |
| **Rotation** | The current PK private key must sign the replacement PK — if lost, requires physical reset to Setup Mode |

**Key Exchange Key (KEK)**

| Property | Detail |
|---|---|
| **What it controls** | Authorization to add/remove entries in db and dbx |
| **Where the private key lives** | HSM — online or offline depending on how frequently db/dbx are updated |
| **Where the public key lives** | Firmware NVRAM (`KEK` authenticated variable) |
| **Typical holders** | The platform owner and/or the OS vendor |

**db Signing Key**

| Property | Detail |
|---|---|
| **What it signs** | Bootloaders, UEFI drivers, option ROMs — any EFI image the firmware should trust |
| **Where the private key lives** | Online HSM (build/release pipeline) |
| **Where the public cert lives** | Firmware NVRAM (`db` authenticated variable) |
| **Rotation** | Enroll a new cert in db (signed by KEK); revoke old cert via dbx if needed |

> **All three private keys** (PK, KEK, db signing) should be generated inside an HSM and configured as non-exportable. The firmware stores only the public halves. See [HSM Use Cases — Secure Boot key signing](02_hsm_in_practice.md#2-secure-boot-key-signing) for practical details.

### Layer 2 — Bootloader

> **Full documentation:** [Secure Boot — Boot Target and Beyond](https://github.com/ManiAm/secure-boot/blob/master/docs/01_secure_boot.md#boot-target-and-beyond)

| Key Name | Algorithm | Private Key Location | HSM Role |
|---|---|---|---|
| Bootloader Kernel-Verification Key | RSA-3072/4096 or Ed25519 | **Online HSM** (build pipeline) | HSM signs kernel + initramfs at build time |
| UKI Signing Key | RSA-2048+ (Authenticode) | **Online HSM** | HSM signs UKI at build time |

Once UEFI Secure Boot verifies and launches the [EFI boot target](https://github.com/ManiAm/secure-boot/blob/master/docs/01_secure_boot.md#after-bds-the-bootloader-handoff), the firmware's job is done. From here, the boot target and any subsequent stages are responsible for continuing the verification chain. The exact chain depends on the platform:

| Platform | EFI Boot Target | What happens next |
|---|---|---|
| Linux with shim (most PCs) | `shimx64.efi` — signed by Microsoft | shim → GRUB/systemd-boot → kernel |
| Linux without shim (custom keys) | `grubx64.efi` or another bootloader — signed by the owner's key in db | Bootloader verifies the kernel directly |
| Linux EFI-stub / UKI | The kernel itself — signed as an EFI executable | Firmware verifies the kernel directly; no intermediate bootloader |

**Bootloader Kernel-Verification Key** (when a bootloader verifies the kernel)

| Property | Detail |
|---|---|
| **What it signs** | The Linux kernel (`vmlinuz`) and optionally the initramfs |
| **Where the private key lives** | Online HSM |
| **Where the public key lives** | Embedded in the bootloader binary or its configuration |
| **Mechanism** | Depends on the boot chain — e.g. GRUB's `check_signatures` uses GPG-format signatures; on shim-based systems the bootloader calls back into shim's verification API using the distro's embedded certificate and MOK (Machine Owner Key) list |

**UKI Signing Key** (when using Unified Kernel Images)

| Property | Detail |
|---|---|
| **What it signs** | The [UKI](https://github.com/ManiAm/secure-boot/blob/master/misc/supplementary_topics.md#initramfs-integrity-and-unified-kernel-images) — a single PE (Portable Executable) binary containing kernel + initramfs + command line |
| **Where the private key lives** | Online HSM |
| **Verification** | The UKI is a standard PE/COFF (Portable Executable / Common Object File Format) binary — the same executable format used by Windows `.exe` files and UEFI applications. It is verified by UEFI Secure Boot (via db), by shim, or by a bootloader such as systemd-boot or GRUB |
| **Advantage** | Kernel, initramfs, and command line are all covered by one signature — no component can be swapped independently |

### Layer 3 — Linux Runtime Integrity

> **Full documentation:** [Linux Runtime Integrity](https://github.com/ManiAm/linux-runtime-integrity)

After the kernel starts, UEFI Secure Boot is no longer involved. The kernel and its subsystems must protect everything that follows using their own keys.

| Key Name | Algorithm | Private Key Location | HSM Role |
|---|---|---|---|
| Kernel Module Signing Key | RSA-4096 or ECDSA P-384 | **Online HSM** via PKCS#11 | HSM signs modules; `scripts/sign-file` supports PKCS#11 |
| IMA Signing Key | RSA-3072/4096 or ECDSA | **HSM** (signing server) | HSM signs files via `evmctl --key pkcs11:URI` |
| EVM Signing Key | RSA or ECDSA | **HSM** or TPM (HMAC mode) | HSM for signature mode; TPM for HMAC mode |
| kexec Kernel Signing Key | RSA-2048+ (Authenticode / PE) | **Online HSM** | Same as kernel/UKI signing key (typically reused) |
| dm-verity Root Hash Signing Key | RSA or ECDSA | **HSM** (build pipeline) | HSM signs the root hash or the image containing it |

**Kernel Module Signing Key**

| Property | Detail |
|---|---|
| **What it signs** | Every `.ko` kernel module (~hundreds to thousands per kernel build) |
| **Where the private key lives** | Online HSM via [PKCS#11 URI](https://docs.kernel.org/admin-guide/module-signing.html); or ephemeral (per-build, destroyed after signing) |
| **Where the public cert lives** | Compiled into the kernel image (`CONFIG_MODULE_SIG_KEY`) — stored in the `.builtin_trusted_keys` keyring |
| **Signing tool** | `scripts/sign-file` (in the kernel source tree) — natively supports PKCS#11 |
| **Enforcement** | `CONFIG_MODULE_SIG_FORCE=y` rejects all unsigned/badly signed modules |

> **Ephemeral key strategy:** Some organizations generate a unique key pair per build, sign all modules, embed the public cert in the kernel, and destroy the private key. The kernel itself is then signed by a persistent HSM key (db signing key or bootloader kernel-verification key). This means modules from one build cannot be loaded into a kernel from another build.

**IMA Signing Key**

| Property | Detail |
|---|---|
| **What it signs** | Individual files — executables, libraries, scripts, configuration files |
| **Where the signature lives** | In each file's `security.ima` extended attribute (xattr) |
| **Where the private key lives** | HSM — accessed via `evmctl --key pkcs11:URI` (or legacy `--engine pkcs11`) |
| **Where the public cert lives** | Kernel `.ima` keyring (loaded at boot) |
| **Enforcement** | IMA appraisal in `enforce` mode blocks access to files with invalid or missing signatures |

**EVM Key**

IMA protects the *contents* of files, but an attacker could tamper with the file's security metadata instead — changing its permissions, SELinux label, or even replacing its IMA signature. EVM (Extended Verification Module) closes this gap by protecting the metadata itself.

| Property | Detail |
|---|---|
| **What it protects** | Security extended attributes (`security.ima`, `security.selinux`, `security.capability`, file uid/gid/mode) |
| **Mode 1 — HMAC** | Symmetric key using HMAC (Hash-based Message Authentication Code) with SHA-1, sealed to the TPM. The TPM releases the key only after a trusted boot. Protects against offline tampering. Allows re-computation when files change at runtime. |
| **Mode 2 — Digital Signature** | Asymmetric key pair. Private key in HSM; public key in kernel `.evm` keyring. Protects against both offline and runtime tampering — but only for files that do not change (because signing requires the HSM, which is not on the device). |
| **HSM role** | In signature mode: HSM signs xattr metadata during the build. In HMAC mode: TPM holds the symmetric key (not HSM). |

**kexec Kernel Signing Key**

| Property | Detail |
|---|---|
| **What it signs** | Replacement kernels loaded via `kexec_file_load()` |
| **Verification** | The running kernel checks the PE/COFF (Authenticode) signature against its keyrings |
| **HSM role** | Typically the same key as the kernel / UKI signing key (db signing key or UKI signing key) — no separate key needed |
| **Enforcement** | `CONFIG_KEXEC_SIG_FORCE=y` rejects unsigned kexec images; Lockdown LSM blocks legacy `kexec_load()` |

**dm-verity Root Hash Signing Key**

dm-verity provides read-only filesystem integrity by building a hash tree (Merkle tree) over every block of a filesystem. A single **root hash** at the top of the tree represents the entire filesystem — if any block is modified, the root hash no longer matches.

| Property | Detail |
|---|---|
| **What it signs** | The root hash of a dm-verity protected filesystem |
| **Where the root hash lives** | Embedded in a signed kernel command line, signed initramfs, or UKI |
| **Default approach** | The root hash is not signed on its own — instead, it is embedded inside an artifact that is already signed (e.g., the kernel command line in a UKI, or a signed initramfs). The HSM protects the key that signs that containing artifact (UKI signing key or bootloader kernel-verification key). |
| **Direct signing** | `veritysetup --root-hash-signature` can attach a PKCS#7 (Cryptographic Message Syntax) signature directly to the root hash, verified by the kernel's trusted keyring. In this case, the HSM signs the root hash itself. |

### Layer 4 — Device Identity and Communication

> **Full documentation:** [Secure Device Provisioning](https://github.com/ManiAm/secure-device-provisioning/blob/master/docs/01_overview.md), [TPM Internals — Key Hierarchy](https://github.com/ManiAm/TPM/blob/master/docs/02-TPM-internals.md#key-hierarchy)

After the platform boots with verified software, it needs to prove its identity to the network and establish secure communication channels. These keys live in the **device TPM** — the HSM is not involved in storing or using them directly. Instead, the HSM protects the **infrastructure CA (Certificate Authority) keys** that *issue certificates* for these device keys. For details on how TPMs and HSMs work together, see [TPM and HSM: Complementary Layers](02_hsm_in_practice.md#tpm-and-hsm-complementary-layers).

> **Key distinction:** In Layers 0–3, the HSM *holds* the signing key directly. In Layer 4, the HSM's role is *indirect* — it holds the CA keys that certify the device's TPM-resident keys.

| Key Name | Algorithm | Private Key Location | Certificate Signed By | HSM's Indirect Role |
|---|---|---|---|---|
| [Endorsement Key (EK)](https://github.com/ManiAm/secure-device-provisioning/blob/master/docs/01_overview.md#1-endorsement-key-ek) | RSA-2048 or ECC P-256 | **Device TPM** (permanent, non-extractable) | TPM manufacturer's CA | HSM holds the **TPM manufacturer's CA** key |
| [Device Identity Key (DevID)](https://github.com/ManiAm/secure-device-provisioning/blob/master/docs/01_overview.md#2-device-identity-devid) | RSA-2048 or ECDSA P-256/P-384 | **Device TPM** (non-extractable) | Vendor CA during manufacturing | HSM holds the **vendor CA** key that signs DevID certs |
| [Attestation Key (AK)](https://github.com/ManiAm/secure-device-provisioning/blob/master/docs/01_overview.md#3-attestation-key-ak) | RSA-2048 or ECC P-256/P-384 | **Device TPM** (restricted signing) | Operator CA via [EnrollZ](https://github.com/ManiAm/secure-device-provisioning/blob/master/docs/04_enrollz.md) | HSM holds the **operator CA** key that signs AK certs |
| TLS Server / mTLS (mutual TLS) Certificate Key | RSA-2048/4096 or ECDSA | **Device TPM** or secure storage | Operator CA, rotated via [CertZ](https://github.com/ManiAm/secure-device-provisioning/blob/master/docs/06_certz.md) | HSM holds the **operator CA** key |

**Endorsement Key (EK)** — the TPM's trust anchor

| Property | Detail |
|---|---|
| **What it does** | Proves the TPM chip itself is genuine hardware — the "birth certificate" of the TPM |
| **Created by** | TPM chip manufacturer (e.g., Infineon, STMicroelectronics, Nuvoton) during chip fabrication |
| **Where the private key lives** | Device TPM — permanent, non-extractable, created at manufacture |
| **Certificate signed by** | TPM manufacturer's CA |
| **Key type** | Restricted **decryption** key — it cannot sign. It is used for [credential activation](https://github.com/ManiAm/TPM/blob/master/docs/02-TPM-internals.md#remote-attestation): a remote server encrypts a secret challenge using the EK's public key, and only the genuine TPM (which holds the matching private key) can decrypt it. This proves the Attestation Key (AK) is bound to real hardware, not a software impersonation. |
| **HSM role** | The **TPM manufacturer's CA** key that signs EK certificates is stored in an HSM. On the operator side, the EK is the trust anchor that all device provisioning depends on — it is retrieved via [OVGS](https://github.com/ManiAm/secure-device-provisioning/blob/master/docs/02_ovgs.md) before the device is even powered on. |

**Device Identity Key (DevID)**

| Property | Detail |
|---|---|
| **Standard** | [IEEE 802.1AR](https://1.ieee802.org/security/802-1ar/) — Secure Device Identity |
| **What it does** | Proves the device's identity over the network (TLS client authentication) |
| **Where the private key lives** | Device TPM (non-extractable) |
| **Certificate signed by** | Vendor CA during manufacturing → optionally replaced by operator CA during [EnrollZ](https://github.com/ManiAm/secure-device-provisioning/blob/master/docs/04_enrollz.md) |
| **HSM role** | The **vendor CA private key** and the **operator CA private key** that sign DevID certificates are stored in HSMs |

**Attestation Key (AK)**

| Property | Detail |
|---|---|
| **What it does** | Signs TPM-generated attestation quotes — Platform Configuration Register (PCR) values — to prove boot state to a remote verifier |
| **Where the private key lives** | Device TPM — restricted signing key (can only sign TPM-generated data) |
| **Certificate signed by** | Operator CA during [EnrollZ](https://github.com/ManiAm/secure-device-provisioning/blob/master/docs/04_enrollz.md), after verifying the AK is bound to a genuine TPM via [credential activation](https://github.com/ManiAm/TPM/blob/master/docs/02-TPM-internals.md#remote-attestation) |
| **HSM role** | The **operator CA private key** that signs AK certificates is stored in an HSM |

**TLS / mTLS Certificate Key**

| Property | Detail |
|---|---|
| **What it does** | Authenticates the device in production network communication (gRPC, HTTPS, mTLS). In mTLS, both the client and server present certificates — standard TLS only authenticates the server |
| **Where the private key lives** | Device TPM or secure storage |
| **Certificate issued by** | Operator CA, rotated via [CertZ](https://github.com/ManiAm/secure-device-provisioning/blob/master/docs/06_certz.md) |
| **HSM role** | The **operator CA** that issues and renews TLS certificates is backed by an HSM |

### Layer 5 — Firmware Updates

> **Related:** [Anti-Rollback, Revocation, and Recovery](https://github.com/ManiAm/secure-boot/blob/master/misc/supplementary_topics.md#3--anti-rollback-revocation-and-recovery)

After a platform is deployed, firmware updates must be authenticated to prevent an attacker from replacing the firmware with a malicious version. The UEFI specification defines **capsule updates** — a signed firmware update package that the current firmware verifies before applying. Think of a capsule as a sealed envelope: the firmware checks the seal (signature) before opening and installing the contents.

| Key Name | Algorithm | Private Key Location | HSM Role |
|---|---|---|---|
| Capsule Signing Key | RSA-2048+ (PKCS#7) | **Online HSM** (release pipeline) | HSM signs every capsule at release time |

**Capsule Signing Key**

| Property | Detail |
|---|---|
| **What it signs** | Firmware update capsules (UEFI capsule format, PKCS#7 signature) |
| **Where the private key lives** | Online HSM (release pipeline) |
| **Where the public cert lives** | Embedded in the current firmware at build time — the firmware uses this cert to verify incoming capsules |
| **Rotation** | A firmware update can include a new capsule verification cert — the current firmware validates the capsule using the old cert, and the new firmware includes the new cert |
| **Anti-rollback** | `LowestSupportedImageVersion` field in the capsule prevents downgrade |

> **Best practice:** Use a separate key for capsule signing, distinct from the PK and the firmware signing key. This limits the damage if any single key is compromised. NIST SP 800-147 recommends protecting firmware update signing keys with the same rigor as the firmware signing key itself.

### Layer 6 — Infrastructure PKI

> **Full documentation:** [Code-Signing Architecture](https://github.com/ManiAm/secure-boot/blob/master/misc/supplementary_topics.md#1--code-signing-architecture), [HSM Use Cases — Certificate Authorities](02_hsm_in_practice.md#1-certificate-authorities)

All the signing keys above are issued by a PKI (Public Key Infrastructure) hierarchy. The HSM protects the CA keys at the top of that hierarchy.

| Key Name | Algorithm | Private Key Location | HSM Role |
|---|---|---|---|
| Root CA Key | RSA-4096 or ECDSA P-384 | **Offline HSM** (vault, key-ceremony only) | HSM generates; used only during ceremonies |
| Intermediate CA Key | RSA-3072/4096 or ECDSA | **HSM** (online, operational) | HSM performs all certificate issuance |
| Code-Signing Certificate Key | RSA-3072/4096 or ECDSA | **Online HSM** (build pipeline) | HSM signs artifacts; cert has `digitalSignature` key usage |

**Root CA Key**

| Property | Detail |
|---|---|
| **What it signs** | Intermediate CA certificates |
| **Where the private key lives** | Offline HSM (vault, key-ceremony access only) |
| **Certificate distribution** | Root CA cert is the trust anchor — distributed to all devices and systems that need to verify anything in the chain |
| **Lifetime** | Long-lived (10–25 years); used only during key ceremonies |
| **FIPS requirement** | [FIPS 140-3 Level 3](02_hsm_in_practice.md#fips-140-certification) is the baseline for publicly trusted CAs |

**Intermediate CA Key**

| Property | Detail |
|---|---|
| **What it signs** | End-entity certificates — code-signing certs, device identity certs, TLS server certs |
| **Where the private key lives** | Online HSM (operational — accessible to certificate issuance systems) |
| **Why separate from Root?** | If the Intermediate CA key is compromised, the Root CA can revoke it and issue a new one. If the Root CA key were used directly, compromise would be catastrophic. |

**Code-Signing Certificate Key**

| Property | Detail |
|---|---|
| **What it signs** | Software artifacts — firmware images, OS images, bootloaders, kernel modules |
| **Where the private key lives** | Online HSM (build pipeline) |
| **Certificate issued by** | Intermediate CA |
| **Key usage** | `digitalSignature` only (not `keyCertSign`). This certificate extension restricts the key to signing software artifacts — it cannot be used to issue other certificates. This limits the damage if the key is compromised. |
| **Why separate from the CA key?** | Separation of duties — if this key is compromised, the attacker can sign artifacts but cannot issue new certificates. The CA revokes the compromised code-signing cert and issues a replacement, limiting the blast radius. |


## Key Lifecycle Considerations

### Offline vs. Online HSM

Not all keys need the same level of protection. Keys that are rarely used and catastrophic if lost belong in an offline (air-gapped) HSM. Keys used in automated pipelines belong in an online HSM. The table below maps each key category to the appropriate deployment posture.

> For a full explanation of online vs. offline HSM concepts, see [Online vs. Offline HSM](02_hsm_in_practice.md#online-vs-offline-hsm).

| Category | Keys | Access Pattern | Risk Profile |
|---|---|---|---|
| **Offline HSM** | OEM Root Key, PK, Root CA | Used during key ceremonies only (months or years apart) | Compromise = catastrophic, no recovery for fused keys |
| **Online HSM** | Firmware signing, db signing, module signing, IMA, capsule signing, Intermediate CA, code-signing | Used by CI/CD pipelines for every build/release | Compromise = serious but recoverable — revoke and re-sign |
| **Device TPM** | DevID, AK, TLS, EVM HMAC | Used by each device at runtime | Compromise = one device, not the fleet |

### Key Rotation

Every key eventually needs to be replaced — either because it has reached its planned lifetime, because a stronger algorithm is needed, or because the key may have been exposed. The difficulty of rotation varies dramatically depending on where the key sits in the trust chain:

| Key | Rotation Mechanism | Difficulty |
|---|---|---|
| OEM Root Key | Cannot be rotated — hash is permanent in fuses | Impossible |
| Firmware Signing Key | Re-sign Key Manifest with OEM Root Key | Requires offline HSM ceremony |
| PK | Sign replacement PK with current PK | Requires offline HSM + firmware update |
| KEK | Sign new KEK enrollment with PK | Requires PK private key |
| db Signing Key | Enroll new cert in db (signed by KEK); revoke old via dbx | Routine — can be automated |
| Module Signing Key | Rebuild kernel with new cert; re-sign all modules | Requires OS update to all devices |
| IMA Signing Key | Add new cert to `.ima` keyring; re-sign affected files | Requires OS update |
| Capsule Signing Key | Include new cert in a firmware update signed by old key | Requires one last firmware update with old key |
| Root CA | Issue a new Root CA cert; distribute to all trust stores | Disruptive — affects everything |
| Intermediate CA | Root CA issues a new Intermediate cert | Routine if Root CA is available |

### What Happens When a Key Is Lost or Compromised

Understanding the impact of key loss or compromise helps prioritize which keys need the strongest protection. Keys higher in the trust chain have a larger blast radius:

| Key | Lost (no backup) | Compromised |
|---|---|---|
| **OEM Root Key** | Fleet-scrap event — no new firmware can be signed for fused CPUs | Attacker can sign firmware for all fused CPUs; no revocation possible |
| **PK** | Reset to Setup Mode (physical access); re-enroll from scratch | Attacker can modify KEK → db → boot anything; re-enroll PK to recover |
| **db Signing Key** | Enroll a new cert in db using KEK | Add old cert to dbx; enroll new cert in db |
| **Module Signing Key** | Rebuild kernel with new key; modules from old builds become unusable | Rebuild kernel + all modules with new key; push OS update |
| **Root CA** | New Root CA must be generated and distributed; all issued certs become unverifiable | Revoke via all trust stores; generate new Root CA; re-issue all intermediate + end-entity certs |
| **Device TPM key** | That one device loses its identity — re-provision it | That one device is compromised — revoke its certificate |


[← Previous: HSM in Practice](02_hsm_in_practice.md) · [Next: HSM Hands-On →](04_hsm_hands_on.md)
