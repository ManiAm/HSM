# Hardware Security Module (HSM)

## Cryptography on a General-Purpose Computer

Before introducing HSMs, it helps to understand what happens when you perform cryptographic operations on an ordinary computer, with no special hardware.

### How keys are generated and used in software

When you run a command like `openssl genrsa -out private.key 2048`, here is what happens inside your machine:

1. **The CPU does the math.** RSA key generation requires finding two large prime numbers (1024 bits each for a 2048-bit key). The CPU generates random candidates, sieves them against small primes, and runs probabilistic primality tests ([Miller-Rabin](https://en.wikipedia.org/wiki/Miller%E2%80%93Rabin_primality_test)). It then computes the RSA modulus, private exponent, and other components using modular arithmetic. All of this is ordinary CPU computation — the same ALU that runs your web browser is doing the cryptography.

2. **RAM holds the key material while it happens.** The prime candidates, intermediate values, and the final private key are processed using CPU registers, caches, and the application's memory. Sensitive key material may therefore exist in the host's main memory (DRAM) during the computation. The operating system manages the memory pages, but any process with sufficient privileges — or any physical access to the RAM chips — can potentially read them.

3. **The key is written to disk.** When the computation finishes, OpenSSL writes the private key to a file (`private.key`). This is a regular file on your filesystem — the same storage that holds your documents, photos, and application data.

<img src="../pics/computer.png" alt="Software-based cryptography on a general-purpose computer — CPU, RAM, and disk" width="500">

Signing works the same way. When you sign a file, the CPU loads the private key from disk into RAM, performs the signing math (modular exponentiation for RSA, elliptic curve scalar multiplication for ECDSA), and writes the signature to a file. The private key sits in RAM for the duration of the operation.

This is how conventional software-based cryptography works when keys are generated, stored, and used directly by applications without hardware-backed key protection. Tools like OpenSSL, GPG, ssh-keygen, `sbsign`, and certificate authority software all follow this model by default. The CPU is the processor, RAM is the workspace, and disk is the long-term storage. There is no separation between the cryptographic operations and everything else running on the machine.

### Why this is a problem

This setup has a fundamental weakness: the private key exists as ordinary data accessible to ordinary software (and hardware).

**On disk — the key is a copyable file:**
- Any user or process with read access to the file can copy it. `cp private.key /tmp/stolen.key` — done.
- If the disk is unencrypted and the machine is stolen, the attacker has the key.
- Backups, snapshots, and VM images may contain the key file. A single careless `rsync` can replicate it to an unprotected location.
- Even if you delete the file, forensic tools may be able to recover it from unwiped disk sectors (depending on the filesystem, storage technology, and whether TRIM or secure erase has been performed).

**In RAM — the key is exposed during use:**
- Malware with sufficient privileges, or malware that compromises the signing application, can extract plaintext key material from the application's memory. Operating systems provide process isolation, but a privilege escalation exploit or a compromised application bypasses it.
- A privileged user (root) can typically dump any process's memory using tools like `gdb` or `/proc/<pid>/mem`. Mechanisms like mandatory access control (SELinux, AppArmor) can restrict this, but add complexity and are not universally deployed.
- DRAM retains data for seconds after power loss. An attacker with physical access can perform a [cold boot attack](https://www.usenix.org/legacy/events/sec08/tech/full_papers/halderman/halderman.pdf) — rebooting the machine from a USB drive and reading residual key material from RAM. Cooling the RAM modules with compressed air extends retention to minutes.
- DMA-capable interfaces (Thunderbolt, FireWire, PCIe) can expose host memory to unauthorized access on systems that lack properly configured DMA protection (such as an [IOMMU](https://en.wikipedia.org/wiki/Input%E2%80%93output_memory_management_unit)). Modern systems can mitigate this, but not all do.

**Limited assurance of audit logging:**
- Conventional software-based signing tools do not provide built-in, tamper-evident audit logging. Auditing *can* be implemented through the application or OS (e.g., Linux `auditd`), but an attacker who compromises the host can also bypass or manipulate those mechanisms.
- If an insider copies the key file, there is no cryptographic record of the copy. The key can be used from another machine without generating any event on the original.

**Dependence on host security:**
- Software-based key protection relies on the security of the host operating system and application — file permissions, process isolation, and optionally passphrase protection or application-level access controls. These are real defenses, but if an attacker gains sufficient control over the host (through a vulnerability, a misconfiguration, or a malicious insider with privileged access), they can bypass all of them and extract the plaintext key.

### Scaling up: from one key to hundreds

For a single developer working on a personal project, software keys may be an acceptable risk. But organizations do not have one key — they have many:

| Environment | Illustrative scale |
|------------|-------------------|
| **Small team** (10 engineers) | Several to dozens of keys: Secure Boot keys, firmware signing keys, TLS certificates, SSH CA keys |
| **Mid-size company** (500 employees) | Dozens to hundreds of keys: multiple product lines, internal CA hierarchy, code signing per platform, cloud service identities |
| **Enterprise** (5,000+ employees) | Thousands or more keys and certificates. Industry surveys report an average of **81,000+ internally trusted certificates** across large organizations ([Keyfactor 2024 PKI & Digital Trust Report](https://whitlockis.com/wp-content/uploads/2024/09/Keyfactor_2024_PKI_Digital_Trust_Report.pdf)). |

> **Note:** The number of certificates is not necessarily equal to the number of unique private keys — one key may be associated with multiple certificates, and some certificates do not involve key generation at all.

At this scale, every problem above compounds:

- **Key sprawl.** Keys get copied to build servers, CI/CD runners, developer laptops, staging environments. No one knows exactly how many copies of the firmware signing key exist or where they are.

- **No single point of control.** Distributed copies of private keys complicate key rotation, revocation, and secure destruction. Even after a certificate is revoked (invalidating trust in that certificate), unauthorized copies of its private key may continue to exist and remain usable for cryptographic operations.

- **Insider risk multiplies.** More people with access means more potential for accidental or intentional key exposure. An engineer who leaves the company may still have a copy of the signing key on a personal device.

- **Blast radius is enormous.** If one signing key is compromised, every product it ever signed is suspect. A leaked firmware signing key means every device that trusts that key is vulnerable. A compromised CA key means every certificate it ever issued is untrustworthy. The higher the key sits in a trust hierarchy, the more damage its loss causes.

- **Compliance becomes harder.** As organizations scale, demonstrating effective key protection, access control, auditability, and lifecycle management becomes increasingly difficult. Auditors ask: *Where is the key? Who has access? When was it last used? Can you prove it was never copied?* Software-based cryptographic modules *can* achieve FIPS validation (e.g., the [OpenSSL FIPS Provider](https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/5586) is FIPS 140-3 Level 1), but certain regulatory frameworks and security policies specifically require hardware-backed key protection at higher assurance levels.

### The core problem

All of these issues trace back to one architectural fact:

> **On a general-purpose computer, there is no dedicated hardware boundary around cryptographic keys.** General-purpose computers *do* have security boundaries — process isolation, CPU privilege levels, virtual memory, and optionally trusted execution environments. But the plaintext private key still exists in the host's memory during use, and software-enforced protections can be bypassed by an attacker with sufficient control over the host.

What you need is a **dedicated hardware device** that:
- Generates keys inside its own hardware, so the plaintext private key does not exist on the host.
- Performs signing and decryption internally, returning only the result.
- Controls whether keys can be exported (non-exportable, or only encrypted under strict policy).
- Maintains its own authentication and access control, independent of the host operating system.
- Supports tamper-evident audit logging of cryptographic operations.

That device is a **Hardware Security Module**.


## What Is an HSM?

A **Hardware Security Module (HSM)** is a dedicated hardware cryptographic device designed to mitigate the risks described above. It typically contains its own processor, cryptographic engines, memory, protected key storage, and specialized firmware — completely separate from the host computer. When a key is generated inside an HSM and configured to prohibit plaintext export, the host application can use the key without ever obtaining its plaintext value. The HSM performs the requested cryptographic operations internally and returns only the results.

Compare the two approaches side by side:

<img src="../pics/system-hsm.png" alt="Comparison of software-based cryptography vs. HSM-based cryptography" width="700">

Depending on the module's capabilities and configured key policies, keys may be non-exportable (the private key can never leave the device) or exportable under controlled conditions (such as encrypted key wrapping for backup to a second HSM).

An HSM can be a USB device plugged into a server, a PCIe card installed inside a server, a network appliance shared by many servers, or a cloud-hosted service. These implementations follow the same standard interfaces (primarily [PKCS#11](#3-the-application-api-pkcs11)), but they differ in performance, physical tamper resistance, and deployment model. The different implementation forms are compared in [HSM Implementations](02_hsm_in_practice.md#hsm-implementations).


## What an HSM Provides

The previous section introduced what an HSM does at a high level — it keeps keys off the host and signs data internally. But how does it actually work inside? What hardware makes this possible?

The sections below walk through the internal components using the [YubiHSM 2](https://docs.yubico.com/hardware/yubihsm-2/datasheet/_static/YubiHSM_2_Technical_Data_Sheet.pdf) as a concrete reference — a USB-A nano HSM (12 × 13 × 3 mm, $650) designed for server-side key management:

<img src="../pics/block-diagram-new.png" alt="YubiHSM 2 Cryptographic Module — Block Diagram" width="650">

The dashed line in the diagram is the **cryptographic boundary** — this is the hardware-enforced separation that a general-purpose computer does not have. Everything inside the boundary (processor, memory, keys, cryptographic operations) is inaccessible from the outside. The host computer communicates with the HSM only through the narrow interfaces at the bottom (USB, etc.) — it can send commands and receive results, but it cannot reach inside. The subsections below walk through each component layer by layer.

### 1. Processor

The YubiHSM 2 is built on the **Infineon SLE78** (part number SLE78CLUFX5000P) — a security microcontroller from the same Infineon product family as the [SLM 9670](https://github.com/ManiAm/TPM) TPM chip used in our TPM project. The SLE78 is designed specifically for tamper-resistant cryptographic applications. The same chip family is used in banking cards, electronic passports, and government ID cards (Common Criteria certified up to Evaluation Assurance Level (EAL) 6+).

Unlike a general-purpose CPU (Intel, AMD, ARM) that runs whatever software is loaded onto it, the SLE78 is a **single-chip secure microcontroller (MCU)** — the processor, memory, cryptographic coprocessors, and storage are all fused into one package. You cannot attach a debugger, flash new firmware, or inspect its internal state from outside.

### 2. Operating system

On top of the processor runs Yubico's **custom proprietary OS**. This is *not* Linux, Windows, or any general-purpose operating system. It is a minimal, purpose-built OS that:

- Receives commands from the host through the USB interface
- Authenticates sessions and enforces access control
- Dispatches cryptographic operations to the coprocessors
- Returns only the result (e.g., a signature) to the host

The firmware (OS + application) is stored in **ROM** (read-only memory) and is locked at manufacturing. This is why the YubiHSM 2's firmware cannot be updated after it ships — the code is immutable.

### 3. Coprocessors (cryptographic engines)

Inside an HSM, **dedicated coprocessors** (labeled "Asymmetric Co-Processor" and "Symmetric Co-Processor" in the block diagram) handle these operations in isolated hardware.

The YubiHSM 2 supports the following algorithms:

| Category | Algorithms |
|----------|-----------|
| **Symmetric encryption** | AES-128, AES-192, AES-256 (ECB, CBC). AES mode availability may depend on firmware version and operating mode. |
| **Asymmetric decryption** | RSA (PKCS#1 v1.5, OAEP) |
| **Hashing** | SHA-1, SHA-256, SHA-384, SHA-512 (used internally with HMAC and asymmetric signatures) |
| **MAC** | HMAC (SHA-1, SHA-256, SHA-384, SHA-512) |
| **Signing** | RSA-2048, RSA-3072, RSA-4096 (PKCS#1 v1.5, PSS); ECDSA (P-224, P-256, P-384, P-521, secp256k1, brainpool); EdDSA (Ed25519) |
| **Key wrap** | AES-CCM wrap (128/192/256-bit); RSA-OAEP asymmetric wrap (firmware v2.4+) |
| **Key agreement** | ECDH (all ECC curves except Ed25519) |

> **Note:** Not all algorithms listed above are available in FIPS-approved mode. For example, RSA PKCS#1 v1.5 signing and secp256k1 are disabled when FIPS mode is active. Always check the [Security Policy](https://csrc.nist.gov/CSRC/media/projects/cryptographic-module-validation-program/documents/security-policies/140sp5302.pdf) for the approved algorithm list.

Enterprise HSMs support all of the above plus higher-throughput processing and a wider range of algorithms. Because the YubiHSM 2's firmware is stored in ROM and cannot be updated, the algorithm set above is what you get for the life of the device. If future cryptographic standards require new algorithms, you would need to replace the device.

### 4. Random number generator (RNG)

When you generate a key with OpenSSL on a regular computer, the random numbers come from the host OS (e.g., `/dev/urandom` on Linux). An HSM does not trust the host for randomness — it has its own hardware entropy source on-chip (visible in the block diagram as "Entropy Source" and "DRBG").

The YubiHSM 2 combines a hardware **True Random Number Generator (TRNG)** with a **Deterministic Random Bit Generator (DRBG)** compliant with [NIST SP 800-90A](https://csrc.nist.gov/pubs/sp/800/90a/r1/final), specifically an AES-256 CTR_DRBG. This subsystem supplies cryptographically secure random data for key generation, nonces, and other cryptographic operations.

An application can also request cryptographically secure pseudorandom bytes from the HSM for external use. The device exposes DRBG output — not raw physical entropy.

### 5. Key storage

On a regular computer, `private.key` is a file on disk — copyable, movable, and readable by anyone with file system access. Inside an HSM, keys are stored in dedicated **non-volatile memory** (the "SSP and Config Storage (NVM)" block in the diagram) that is only accessible through the HSM's own authenticated interfaces.

Everything stored inside the YubiHSM 2 is called an **object**. Each object occupies one **slot** in the device's internal memory. The different types of objects are:

- **Symmetric keys** — AES keys for encryption operations.
- **Asymmetric private keys** — RSA or ECC keys generated on-device or imported under wrap.
- **HMAC keys** — for message authentication.
- **Wrap keys** — used to export/import other keys in encrypted form (for backup or transfer to another YubiHSM 2).
- **Authentication keys** — used to establish encrypted sessions with the device.
- **Opaque data objects** — arbitrary binary data such as X.509 certificates.

All objects are stored internally in the device — not on the host. The YubiHSM 2's storage capacity:

| Resource | Capacity |
|----------|---------|
| Object slots | 256 |
| Total storage | 128 KB |
| Max RSA-2048 keys | 127 (assuming one authentication key) |
| Max RSA-3072 keys | 93 |
| Max RSA-4096 keys | 68 |
| Max ECC keys (any curve) | 255 |

> **Is 256 slots enough?** An HSM does not store every key an organization uses. It protects only the most critical ones — CA root keys, issuing CA keys, code signing keys, and similar high-value secrets. Those few keys then sign or issue the thousands of certificates and tokens the organization needs. A small-to-mid-size deployment typically requires only a handful of key objects, well within 256 slots. Yubico positions the YubiHSM 2 for exactly this use case: "[a] comprehensive cryptographic toolbox for low-volume operations." Organizations with tens of thousands of keys across multiple business units would use enterprise-grade network HSMs that support far larger key stores — see [HSM Implementations](02_hsm_in_practice.md#hsm-implementations) for a comparison of form factors.

### 6. Tamper protection

As discussed earlier, if someone steals a server, they get the keys stored on its disk. Tamper protection is the HSM's answer to that physical threat — it makes the device resistant to being opened, probed, or physically attacked to extract key material.

There are different levels of tamper protection, from basic to advanced:

- **Tamper-evident** — the simplest level. The device is sealed so that any attempt to open it leaves visible evidence (broken seals, scratched coatings). You can detect that someone tried, but it does not actively stop them.

- **Tamper-resistant** — the device is physically difficult to open or probe. The chip packaging is hard, opaque, and resistant to removal or micro-probing.

- **Tamper-responsive** — the most advanced level. The device actively detects intrusion attempts and automatically destroys (zeroizes) key material before an attacker can extract it.

<img src="../pics/tamper-protection.png" alt="Tamper protection levels — tamper-evident, tamper-resistant, and tamper-responsive" width="900">

The YubiHSM 2 is a **single-chip** module — the entire cryptographic module is one integrated circuit. Its IC package is hard, opaque, tamper-evident, and removal-resistant ([FIPS 140-3 Security Policy §7.1](https://csrc.nist.gov/CSRC/media/projects/cryptographic-module-validation-program/documents/security-policies/140sp5302.pdf)). It requires periodic physical inspection to detect tampering.

Larger enterprise HSMs (Thales Luna, Entrust nShield) are **multi-chip standalone** modules — multiple chips inside a heavy steel enclosure. These use active tamper meshes (sensor circuits running through the casing) that can trigger automatic key zeroization when breached.

Both types can achieve FIPS 140-3 Level 3 certification, but through different physical security mechanisms appropriate to their module type. See [FIPS 140 Certification](02_hsm_in_practice.md#fips-140-certification) for the full breakdown of certification levels.

### 7. Audit logging

As discussed earlier, software-based key usage has limited audit assurance — an attacker with root access can disable or tamper with log files. An HSM addresses this by keeping its own internal log that the host operating system cannot modify.

The YubiHSM 2 maintains an internal log stored in non-volatile memory — the same protected storage where keys live. The log holds up to **62 entries**. Each entry records what operation was performed and which authentication key authorized it. The entries are cryptographically chained — each entry includes a hash of the previous one, forming a chain similar to a blockchain. If anyone tries to remove or modify an entry after extracting the log, the broken chain makes the tampering detectable.

A few important details about how logging works on the YubiHSM 2:

- **Disabled by default** — logging must be explicitly enabled, either per command (`command-audit`) or globally (`force-audit`).
- **With `force-audit` enabled** — the device refuses to perform operations when the log is full, ensuring no operation goes unrecorded.
- **Without `force-audit`** — the log acts as a circular buffer, overwriting the oldest entries when full.
- **62 entries is small** — applications should periodically retrieve and archive log entries to an external system.

### 8. Host interface

The block diagram shows the bottom layer: the physical connections between the HSM and the outside world (USB Interface, Touch Interface, LED Interface, I²C Interface, Power). The host interface determines how the HSM is deployed, shared, and scaled. Depending on the product, HSMs connect via **USB**, **PCIe**, **Ethernet**, or **cloud APIs** — see [HSM Implementations](02_hsm_in_practice.md#hsm-implementations) for a full comparison of form factors. The YubiHSM 2 connects via **USB**.

How applications communicate with the HSM through this interface — including the connector daemon, encrypted sessions, and the PKCS#11 API — is covered in the next section.


## Communicating with an HSM

The previous section walked through the hardware components inside an HSM. Before we look at access control and key management, we need to understand how an application talks to the device. An application never reads key material from the HSM — it sends requests ("sign this data", "decrypt this message") and receives results back. This section explains how that communication works.

<img src="../pics/HSM-communication.png" alt="HSM communication stack — physical transport, encrypted session, and application API" width="800">

### 1. Physical connection (transport)

The first question is: how do bytes travel between your application and the HSM?

The YubiHSM 2 connects via **USB**. There are two ways your application can reach it:

- **Direct USB** — the application communicates with the device over USB using the `yhusb://` protocol. This is the simplest setup: your application and the HSM are on the same machine.

- **Via `yubihsm-connector`** — a small daemon that listens on an HTTP port (default: `localhost:12345`) and proxies requests to the USB device. Your application sends HTTP requests to the connector, and the connector forwards them over USB. This allows the HSM to be shared over the network.

> **Important:** The connector is **not a trusted component**. It simply shuttles bytes back and forth. All encryption happens end-to-end between your application and the HSM — the connector cannot read or modify the data it carries. This is possible because of the encrypted session described next.

### 2. Encrypted sessions (SCP03)

Before an application can send commands to the HSM, it must establish an **encrypted session**. Without a valid session, the device ignores all commands. The YubiHSM 2 uses **SCP03** (Secure Channel Protocol 03, a [GlobalPlatform](https://globalplatform.org/) standard) — an **authenticated key establishment protocol** that provides mutual authentication, session key derivation, and encrypted messaging. Here is how it works in simple terms:

1. **Both sides share a secret.** The HSM stores an authentication key object (two AES-128 keys). The application also knows these keys (derived from a password, or stored on a YubiKey via YubiHSM Auth).
2. **Challenge-response handshake.** The application generates a random challenge and sends it to the HSM. The HSM generates its own random challenge. Both sides use the shared keys plus both challenges to independently derive three temporary **session keys**:
   - **S-ENC** — encrypts commands and responses
   - **S-MAC** — authenticates commands (proves the message was not tampered with)
   - **S-RMAC** — authenticates responses
3. **Mutual authentication.** Both sides prove they derived the same session keys. If either side fails, the session is rejected.
4. **Encrypted communication.** Every command and every response within the session is encrypted and authenticated using the session keys. Even if someone intercepts the traffic (e.g., between your application and the connector), they see only encrypted data.
5. **Session ends.** When the application is done, the session is closed and the temporary session keys are discarded.

The YubiHSM 2 supports up to **16 concurrent sessions**. Each session is independently authenticated and encrypted. Newer firmware also supports **SCP11** for asymmetric (certificate-based) authentication — the same concept, but using ECC key pairs instead of shared AES keys.

### 3. The application API (PKCS#11)

With the transport and encrypted session in place, the application needs an **API** — a set of functions to call. The most widely used HSM API is **PKCS#11** (also called "Cryptoki").

PKCS#11 is a standard C API that lets applications use keys stored inside an HSM without ever seeing the key material. It is to HSMs what a standard database API (like ODBC) is to databases — a vendor-neutral interface. The same application code can work with different HSMs by loading a different vendor library.

Here is how it works:

**Step 1: Load the vendor's library.** Each HSM vendor ships a shared library that implements PKCS#11. Your application loads it at runtime.

| HSM | PKCS#11 library |
|-----|----------------|
| YubiHSM 2 | `yubihsm_pkcs11.so` |
| Thales Luna | `libCryptoki2_64.so` |
| SoftHSM2 (testing) | `libsofthsm2.so` |

> **Note:** `libykcs11.so` is the PKCS#11 library for **YubiKey PIV**, not YubiHSM 2. These are different products with different libraries.

**Step 2: Discover, connect, and authenticate.** The application initializes the library, discovers available HSM tokens (called "slots"), opens a session, and logs in.

**Step 3: Use keys.** The application finds a key by its label or ID, then calls signing or decryption functions. The HSM performs the operation internally and returns only the result — the key never leaves the device.

**Step 4: Clean up.** Log out, close the session, finalize the library.

The complete call sequence:

<img src="../pics/hsm-flow.png" alt="PKCS#11 call sequence — initialize, open session, login, sign, logout, close, finalize" width="850">

*A typical PKCS#11 signing workflow. The application loads the vendor's PKCS#11 library, initializes it, discovers available tokens, opens a session, and authenticates. It then locates a key by its handle (never the key itself), prepares a signing operation, and calls `C_Sign` — the HSM performs the signature internally and returns only the result. Finally, the application logs out, closes the session, and shuts down the library. The private key material never leaves the HSM at any point in this sequence.*

In practice, applications keep sessions open and reuse them across multiple operations rather than initializing and finalizing for every signature.

**Portability:** In theory, you can switch HSM vendors by loading a different shared library. In practice, vendor-specific differences in supported algorithms, object attributes, and session limits may require some application changes. Nevertheless, tools like OpenSSL, sbsign (for Secure Boot image signing), and certificate authority software all support PKCS#11 as a backend, making it the best starting point for HSM integration.

The Raspberry Pi [`rpi-sb-provisioner`](https://github.com/raspberrypi/rpi-sb-provisioner/blob/main/docs/hsm-support.md) uses this exact stack to sign secure boot artifacts with an HSM-held key:

```
rpi-sb-provisioner → OpenSSL 3 pkcs11-provider → p11-kit → vendor PKCS#11 module (.so) → HSM
```

### 4. Other interfaces

PKCS#11 is the most universal interface, but not the only one:

| Interface | Description | Used by |
|-----------|------------|---------|
| **Microsoft CNG (KSP)** | Windows Key Storage Provider API. The YubiHSM 2 ships a KSP for Windows integration. | Active Directory Certificate Services, Windows code signing |
| **Java JCA/JCE** | Java Cryptography Architecture. Some enterprise HSMs provide JCE providers. | Java-based applications, enterprise middleware |
| **Vendor-specific SDKs** | Native C/Python libraries that expose the full device feature set beyond what PKCS#11 covers. The YubiHSM 2 ships `libyubihsm` (C) and a Python SDK. | Automation, custom tooling, CI/CD pipelines |
| **Cloud HSM SDKs** | Cloud provider APIs (e.g., AWS CloudHSM SDK, Google Cloud KMS `libkmsp11`). | Cloud-native workloads |

> **Note:** Start with PKCS#11. Use vendor-specific SDKs only when PKCS#11 does not expose a feature you need (e.g., attestation, audit log retrieval).


## Access Control and Key Lifecycle

Now that we understand how an application connects and communicates with the HSM (transport, encrypted sessions, and the PKCS#11 API), this section covers the rules the HSM enforces — who can access which keys, and how keys are managed through their lifecycle.

### 1. Authentication and access control

An HSM enforces strict access control over its keys. Not every authenticated user can use every key. The YubiHSM 2 controls access through three concepts, explained below from simplest to most advanced.

**Domains — which objects can you see?**

A domain is a logical grouping — think of it like a room in a building. The YubiHSM 2 has **16 domains**. Every object (key, certificate, etc.) belongs to one or more domains, and every authentication key also belongs to one or more domains. A session can only access objects that share at least one domain with the authentication key used to open it.

For example, you could put email signing keys in Domain 1 and database encryption keys in Domain 2. The authentication key for the email application is assigned to Domain 1 only, and the database application's key to Domain 2 only. Neither application can see or use the other's keys — even though they share the same physical device.

**Capabilities — what operations can you perform?**

Capabilities are specific permissions — like "sign data", "generate a key", or "delete a key." They work at **two levels**:

1. The **authentication key** has a set of capabilities — what operations sessions opened with this key are allowed to perform.
2. Each **object** (e.g., a signing key) also has a set of capabilities — what operations that specific object can be used for.

Both must agree. If the authentication key allows signing but the target key does not, the operation is rejected — and vice versa.

Some commonly used capabilities:

| Capability | What it allows |
|-----------|---------------|
| `sign-pkcs` | Sign data using RSA PKCS#1 v1.5 |
| `sign-ecdsa` | Sign data using ECDSA |
| `generate-asymmetric-key` | Generate new asymmetric key pairs |
| `export-wrapped` | Export objects encrypted under a wrap key |
| `delete-asymmetric-key` | Delete asymmetric keys |

For example, an operator who signs firmware gets an authentication key with `sign-pkcs` only. An administrator who sets up keys gets `generate-asymmetric-key` and `delete-asymmetric-key`. Neither can perform the other's operations.

**Delegated capabilities — what can you create?**

When an authentication key creates a new object, the new object cannot have more permissions than the authentication key is allowed to grant. This prevents a lower-privileged operator from creating keys with higher privileges than their own.

**Putting it all together:** To sign using an RSA key, three checks must all pass:

1. The authentication key and the target key must share at least one **domain**.
2. The authentication key must have the `sign-pkcs` **capability**.
3. The target key must also have the `sign-pkcs` **capability**.

Enterprise HSMs extend this further with **[quorum authentication (M-of-N)](02_hsm_in_practice.md#quorum-authentication-m-of-n)** — requiring multiple operators with smart cards to authorize sensitive operations like generating or accessing root keys.

### 2. Key lifecycle management

An HSM manages keys through their entire lifecycle:

| Phase | What happens |
|-------|-------------|
| **Generation** | Key is generated inside the HSM using its internal RNG. For non-exportable keys, the private key never exists outside the hardware boundary. |
| **Import** | Keys generated externally can also be imported into the HSM — either encrypted under a wrap key or through an authenticated secure channel. Imported keys receive the same HSM protections as on-device-generated keys, though attestation cannot prove on-device generation for imported keys. |
| **Attestation** | The HSM can produce a certificate proving that a key was generated on-device (not imported). The YubiHSM 2 uses a device-specific Yubico attestation key for this. Verify the attestation certificate chain *and* the object attributes — on-device generation alone does not establish non-exportability. |
| **Use** | Applications request cryptographic operations (sign, decrypt, wrap). The HSM performs them internally and returns only the result. |
| **Backup** | Keys configured as exportable-under-wrap can be exported encrypted under a wrap key (AES-CCM, or RSA wrapping on firmware 2.4+) and imported into a second HSM. The key is never in plaintext outside the hardware. The YubiHSM 2 supports M-of-N control over wrap keys (implemented in software by the YubiHSM Manager tool — this is for backup key reconstruction, not per-operation quorum). |
| **Rotation** | A new key is generated, the old key is retained or destroyed according to policy. |
| **Destruction** | The key is permanently deleted from the device (overwritten with zeros). Note: deleting a key from one HSM does not destroy its backups or replicas — those must be managed separately. |

---

[Next: HSM in Practice →](02_hsm_in_practice.md)
