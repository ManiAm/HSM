# HSM in Practice

This document covers the practical side of HSMs — certification, form factors, use cases, limitations, and key protection recommendations. For the foundational material — what an HSM is, its internal components, how to communicate with it, and access control — see [What Is an HSM?](01_what_is_an_hsm.md).


## FIPS 140 Certification

An HSM claims to protect your keys in dedicated hardware — but how do you know the device actually delivers on that promise? The answer is **independent certification**. Before trusting a device with your most sensitive keys, you want proof that a third-party lab has tested its security claims against a recognized standard.

The standard for this is **FIPS 140** (Federal Information Processing Standard 140) — a U.S. and Canadian government standard administered by [NIST](https://www.nist.gov/). An accredited laboratory tests the cryptographic module (which can be an HSM, a TPM, or even a software crypto library) against FIPS 140's requirements, and NIST issues a validation certificate if it passes.

### The four security levels

FIPS 140 defines four levels. Each level builds on the one below it, adding stricter physical and logical protections:

| FIPS Level | What It Means |
|------------|--------------|
| **1** | The module uses approved algorithms and runs self-tests at startup. No physical protection is required — a pure software module (like [OpenSSL's FIPS provider](https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/5586)) can achieve this level. Think of it as: *"the crypto math is correct."* |
| **2** | Everything in Level 1, plus **tamper-evident** packaging (seals, coatings) so you can tell if someone tried to open the device. It also requires **role-based authentication** — users must log in as specific roles (e.g., "operator" vs. "administrator") before using the module. |
| **3** | Everything in Level 2, plus stronger physical protection and **identity-based authentication** (each operator is individually identified, not just assigned a generic role). The specific physical requirements depend on the module type — a multi-chip standalone module (network HSM in a steel enclosure) has different requirements than a single-chip module (USB HSM). **This is the level most production HSMs are certified to.** |
| **4** | The highest level. Everything in Level 3, plus the device must detect and respond to environmental attacks (abnormal voltage, temperature) and require multi-factor authentication for operators. Few commercial HSMs pursue Level 4. |

### Why Level 3 is the standard

Most HSMs used in production target **Level 3** because many industry standards and regulations require it. For example, the CA/Browser Forum Baseline Requirements (§6.2.7) require publicly trusted Certificate Authorities to store their private keys in a module validated at FIPS 140-2/3 Level 3, or an equivalent [Common Criteria](https://www.commoncriteriaportal.org/) Protection Profile at Evaluation Assurance Level (EAL) 4 or higher. In practice, if you are protecting keys that others rely on (CA keys, firmware signing keys, Secure Boot keys for shipped products), Level 3 is the baseline expectation.

### FIPS 140-2 vs. FIPS 140-3

The original standard, **FIPS 140-2**, was issued in 2001 and served the industry for two decades. It has been superseded by **FIPS 140-3** (effective 2019, mandatory for all new certifications since 2021). The four levels are conceptually the same, but FIPS 140-3 tightens requirements around software integrity, resistance to non-invasive attacks (such as power analysis), and lifecycle assurance. It also aligns with the international standard ISO/IEC 19790.

For new deployments, only products with a current **FIPS 140-3** certificate should be considered. Older FIPS 140-2 certificates are on the NIST Historical List and will eventually expire.

### Common HSMs and their certifications

| Product | FIPS Certification |
|---------|-------------------|
| **YubiHSM 2 FIPS** (v2.4) | FIPS 140-3 Level 3 ([certificate #5302](https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/5302)) |
| **YubiHSM 2 FIPS** (v2.2) | FIPS 140-2 Level 3 (now on historical list) |
| **Thales Luna Network HSM 7** | FIPS 140-3 Level 3 |
| **Entrust nShield 5** | FIPS 140-3 Level 3 |
| **AWS CloudHSM** | FIPS 140-3 Level 3 |
| **Azure Dedicated HSM** | FIPS 140-2 Level 3 (being retired July 2028; replaced by Azure Managed HSM and Azure Cloud HSM) |


## HSM Implementations

The HSM concept — hardware-enforced key protection — is implemented across a range of physical form factors. Each makes a different tradeoff between cost, throughput, and deployment complexity. The subsections below walk through each one.

### 1. USB HSM

A USB HSM is a small, self-contained device that plugs directly into a server's USB port. It is the simplest and most affordable way to add hardware key protection to an existing system.

**How it works:** The device connects over USB and appears to the host as a cryptographic token. Applications communicate with it through PKCS#11 (or a vendor SDK), and all key operations happen inside the device. A connector daemon (like Yubico's `yubihsm-connector`) can optionally expose the device over the network, allowing remote applications to use it — though throughput remains limited by the device's single-threaded processor and USB interface.

**What to expect:**

- **Size:** Roughly thumb-drive-sized (the YubiHSM 2 is just 12 × 13 × 3 mm and weighs 1 g).
- **Throughput:** Low — single-digit to low double-digit signing operations per second. The YubiHSM 2 performs about 7 RSA-2048 or 13 ECDSA P-256 signatures per second. Multiple devices can be load-balanced for higher throughput.
- **Storage:** Limited — typically dozens to a few hundred key slots (256 on the YubiHSM 2, up to 38 RSA-2048 or 300 ECC-256 on the Nitrokey HSM 2).
- **High availability:** None built in. If the device fails, you need a backup unit with wrapped key copies.

**Examples:**

| Product | Price | Certification | Notes |
|---------|-------|--------------|-------|
| [**YubiHSM 2**](https://www.yubico.com/product/yubihsm-2/) | $650 (standard), $950 (FIPS) | FIPS 140-3 Level 3 (FIPS model) | 256 key slots, 16 concurrent sessions, immutable firmware |
| [**Nitrokey HSM 2**](https://shop.nitrokey.com/shop/nkhs2-nitrokey-hsm-2-7) | €109 ($119) | Common Criteria EAL 6+ (security controller) | Open-hardware, M-of-N access control, 76 KB EEPROM, supports RSA up to 4096 and ECC up to P-521 |

<img src="../pics/HSM-USB.png" alt="segment" width="300">

**Best for:** Small teams, offline root CAs, homelabs, Secure Boot signing for small-to-medium deployments, and any scenario where a handful of high-value keys need hardware protection without enterprise infrastructure.

### 2. PCIe HSM

A PCIe HSM is a card installed directly inside a server's PCIe slot. It sits on the server's internal bus rather than connecting over USB, which gives it significantly lower latency and higher throughput.

**How it works:** The card plugs into a standard PCIe slot and is managed through the same APIs (PKCS#11, vendor SDKs) as other HSM types. Because it lives inside the server, only that server can use it directly — there is no built-in network sharing (though the host can expose the HSM's services to other machines through application-level protocols).

**What to expect:**

- **Form factor:** Low-profile PCIe card (fits standard server racks).
- **Throughput:** Significantly higher than USB — hundreds to tens of thousands of operations per second depending on the model.
- **Firmware:** Updatable on most models (unlike the YubiHSM 2), including support for post-quantum algorithms on newer hardware.
- **Network sharing:** None built in — the card is locked to the server it is installed in.

**Examples:**

| Product | Price | Certification | Notes |
|---------|-------|--------------|-------|
| [**Thales Luna PCIe HSM 7**](https://thalesdocs.com/gphsm/luna/7/docs/pci/Content/PDF_PCI/Product%20Overview.pdf) | Varies by model | FIPS 140-3 Level 3 | Same performance tiers as the Luna Network HSM — up to 10,000 RSA-2048 tps and 22,000 ECC P-256 tps (A790/S790). Password (A series) or multi-factor PED (S series) authentication. |
| [**Entrust nShield 5s**](https://www.entrust.com/products/hsm/nshield-5s) | From £11,700 (Base) to €28,000+ (Mid) | FIPS 140-3 Level 3, Common Criteria EAL 4+ | Base/Mid/High tiers. High model: up to 12,310 RSA-2048 tps and 26,160 ECC P-256 tps. Native post-quantum algorithm support (ML-DSA, ML-KEM, SLH-DSA). |

<img src="../pics/HSM-PCI.png" alt="segment" width="500">

**Best for:** Single-server deployments that need high throughput and low latency — such as a dedicated signing server, TLS offload appliance, or certificate authority server.

### 3. Network HSM

A network HSM is a dedicated rack-mount appliance that connects to your infrastructure over Ethernet. Multiple servers and applications can share it simultaneously, making it the standard choice for enterprise deployments.

**How it works:** The appliance sits on the network, typically in a secured data center or server room. Applications on any authorized server connect to it over Ethernet using PKCS#11 client libraries or vendor SDKs. The HSM partitions its key storage so that multiple applications can each have isolated access to their own keys on the same physical device. Enterprise models support clustering — multiple HSMs acting as one logical unit — for high availability and load balancing.

**What to expect:**

- **Form factor:** 1U rack-mount appliance, typically in a heavy steel enclosure with active tamper response (tamper meshes that zeroize keys on breach detection).
- **Throughput:** High — thousands to tens of thousands of operations per second.
- **Partitions:** Multiple isolated partitions per device (up to 100 on the Thales Luna A790/S790), so different teams or applications can share one appliance without seeing each other's keys.
- **High availability:** Clustering and replication across multiple appliances for automatic failover.
- **Authentication:** Multi-factor quorum authentication (PED with smart cards) for sensitive operations.
- **Cost:** Tens of thousands of dollars, plus ongoing maintenance and secure facility requirements.

**Examples:**

| Product | Price | Certification | Notes |
|---------|-------|--------------|-------|
| [**Thales Luna Network HSM 7**](https://cpl.thalesgroup.com/sites/default/files/content/product_briefs/luna-network-attached-hsm-7-pb.pdf) | $40,000–$61,000+ (varies by model) | FIPS 140-3 Level 3 | A700/A750/A790 (password) and S700/S750/S790 (PED). Up to 100 partitions, up to 64 MB memory. A790/S790 maximum performance: 10,000 RSA-2048 tps, 22,000 ECC P-256 tps. |
| **Entrust nShield Connect XC** | $15,000–$50,000+ | FIPS 140-2 Level 3 | End of sale October 2025, end of maintenance December 2027. Existing deployments should plan migration to the nShield 5 platform. |
| **Utimaco CryptoServer** | $10,000–$30,000 | FIPS 140-2 Level 3 | LAN-attached. Se-Series and CP5 product lines. |

<img src="../pics/HSM-Network.png" alt="segment" width="900">

**Best for:** Enterprise deployments where multiple applications share cryptographic services — public CAs, large-scale code signing, financial services, and any organization that needs high availability, partitioned access, and multi-operator controls.

### 4. Cloud HSM

A cloud HSM is a hardware security module hosted in a cloud provider's data center and accessed over the network. The cloud provider manages the physical hardware; you manage the keys and access policies. This eliminates physical infrastructure entirely, but means trusting the provider's data center security and availability.

**How it works:** You provision an HSM cluster (or pool) in your cloud account, and the provider allocates HSM hardware in their data center. Your applications connect through a Virtual Private Cloud (VPC) endpoint, and all key operations happen on the provider's HSM hardware. The provider handles physical security, hardware maintenance, and firmware updates. You retain control of key creation, access policies, and key lifecycle.

Cloud HSMs fall into two broad categories:

- **Dedicated (single-tenant):** You get your own HSM hardware. Full PKCS#11 access, your own admin. Examples: AWS CloudHSM, Azure Cloud HSM.
- **Managed (provider-operated):** The provider manages the HSM pool. You interact through the provider's API (not raw PKCS#11). Examples: Azure Managed HSM, GCP Cloud HSM.

**What to expect:**

- **Throughput:** Scales with the number of HSM instances. An AWS CloudHSM two-instance cluster delivers about 2,000 RSA-2048 or 3,000 ECC P-256 signatures per second.
- **High availability:** Multi-AZ (Availability Zone) deployments for automatic failover. Production deployments typically require a minimum of two HSM instances.
- **No physical management** — the provider handles all hardware, patching, and physical security.
- **Provider dependency** — your keys are in the provider's infrastructure. Migrating to a different provider or on-premises may require re-keying.

**Examples:**

| Product | Pricing | Certification | Notes |
|---------|---------|--------------|-------|
| [**AWS CloudHSM**](https://aws.amazon.com/cloudhsm/pricing/) | $1.60/hr per HSM instance ($1,168/month) | FIPS 140-3 Level 3 | Single-tenant. PKCS#11, JCE, CNG. Minimum 2 instances recommended for production HA ($2,336/month). The legacy hsm1.medium type is deprecated; use hsm2m.medium for new clusters. |
| [**Azure Managed HSM**](https://learn.microsoft.com/en-us/azure/key-vault/managed-hsm/overview) | $3.20/hr per pool ($2,336/month) | FIPS 140-3 Level 3 | Single-tenant, fully managed. Integrates with Azure Key Vault. Uses Marvell LiquidSecurity HSM adapters. |
| [**GCP Cloud HSM**](https://cloud.google.com/kms/pricing) | Per-key-version + per-operation | FIPS 140-2 Level 3 | Multi-tenant with logical isolation. HSM key versions from $1.00/month. Cryptographic operations from $0.03/10K (symmetric, RSA-2048) to $0.15/10K (RSA-3072+, ECC). |

> **Note:** Azure Dedicated HSM (FIPS 140-2 Level 3) is being retired in July 2028 and replaced by Azure Managed HSM and Azure Cloud HSM. New deployments should use one of the replacement services.

**Best for:** Cloud-native workloads, organizations that want HSM-grade protection without managing physical hardware, and teams already invested in a specific cloud ecosystem.

### 5. Software HSM (development and testing only)

A software HSM implements the PKCS#11 interface entirely in software, with no dedicated hardware. It lets you develop and test HSM-integrated applications without purchasing a physical device.

**How it works:** The software HSM runs as a library on your machine. It creates virtual "tokens" with PINs and key slots, just like a real HSM. Your application loads the software HSM's PKCS#11 library (`libsofthsm2.so`) instead of a hardware vendor's library. The API calls are identical — `C_Initialize`, `C_OpenSession`, `C_Sign`, and so on — so your code works the same way it would with real hardware.

**What it does not provide:** A software HSM has no hardware security boundary. Keys are stored as encrypted files on your filesystem — SoftHSM2 encrypts sensitive object attributes using a key derived from the token PIN, but there is no tamper-resistant hardware enforcing access. There is no isolated processor and no physical separation between key material and the host. An attacker with access to the token files can copy them and attempt offline recovery. Do not use it for production keys.

**The standard tool:**

[**SoftHSM2**](https://github.com/opendnssec/SoftHSMv2) (free, open source) — originally developed as part of the OpenDNSSEC project. It supports RSA, ECDSA, AES, and HMAC key operations through a standard PKCS#11 (Cryptoki 2.40) interface. Available on all major Linux distributions (`apt install softhsm2`), macOS (via Homebrew), and from source.

**Best for:** Development, CI/CD pipelines, automated testing, and learning the PKCS#11 API — anywhere you need a working PKCS#11 token without the cost or complexity of real hardware. See [HSM Hands-On](04_hsm_hands_on.md) for a step-by-step guide using SoftHSM2.

### Choosing an implementation

No single form factor fits all scenarios. Use this summary to compare:

| Factor | USB HSM | PCIe HSM | Network HSM | Cloud HSM | Software HSM |
|--------|---------|----------|-------------|-----------|--------------|
| **Cost** | $100–$950 | $11,000–$30,000+ | $15,000–$61,000+ | $1,100–$2,400+/month | Free |
| **Throughput** | 1–15 ops/sec | 100s–10,000s ops/sec | 1,000s–22,000 ops/sec | 100s–7,000 ops/sec (scales with instances) | Host CPU speed |
| **Network sharing** | Via connector daemon | No (single server) | Yes (built-in) | Yes (cloud VPC) | N/A |
| **High availability** | No (manual backup) | No | Yes (clustering) | Yes (multi-AZ) | N/A |
| **Physical management** | Plug in USB | Install in server | Rack-mount + secure facility | None (provider-managed) | None |
| **Production use** | ✓ | ✓ | ✓ | ✓ | ✗ |


## Online vs. Offline HSM

Regardless of form factor, an HSM can be deployed in two fundamentally different postures — **online** or **offline** — depending on how sensitive the key it protects is and how often it needs to be used.

An **online HSM** is powered on, connected to the network (or at least to a build server), and available for automated operations. Applications call it via PKCS#11 or a vendor API as part of normal workflows — signing builds, issuing certificates, processing transactions. The HSM enforces access control and keeps the private key inside its hardware boundary, but it is always reachable.

An **offline HSM** is powered off, physically disconnected from all networks, and stored in a secured location (a vault or safe). It is brought online only during controlled events — typically a [key ceremony](#key-ceremonies-and-quorum-authentication) or a key rotation — and powered down again immediately afterward. No automated system can reach it.

| | Online HSM | Offline HSM |
|---|---|---|
| **State** | Powered on, connected | Powered off, air-gapped |
| **Access pattern** | Automated — CI/CD pipelines, certificate issuance, signing servers | Manual — witnessed ceremonies, months or years apart |
| **Example keys** | Firmware signing key, db signing key, kernel module signing key, intermediate CA key, code-signing key | OEM root key (fused hash), Platform Key (PK), root CA key |
| **Risk if compromised** | Serious but recoverable — revoke the key, re-sign with a new one | Catastrophic — may be unrecoverable (e.g., fused OEM root key) |
| **Physical setup** | Rack-mounted in a data center, plugged into a build server, or cloud-hosted | Stored in a vault or safe; brought out only for ceremonies |

The same physical device can serve as either — a YubiHSM 2 used for daily Secure Boot signing is an online HSM; the same model locked in a safe holding a root CA key is an offline HSM. The distinction is about **deployment posture**, not hardware.

> **Rule of thumb:** If a key is used frequently and can be rotated or revoked if compromised, protect it with an online HSM. If a key is rarely used and compromise would be catastrophic or irrecoverable, protect it with an offline HSM and access it only through formal ceremonies.



## HSM Use Cases

HSMs are used wherever high-value cryptographic keys need protection that software alone cannot provide. This section walks through the most common use cases — what the HSM protects, why it matters, and how the integration typically works.

### 1. Certificate authorities

A Certificate Authority (CA) issues digital certificates that let browsers, devices, and applications verify identities. The CA's root private key is the ultimate trust anchor — every certificate it issues traces back to this key. If the root key is compromised, every certificate the CA ever issued becomes suspect.

**Why an HSM is required:** The [CA/Browser Forum Baseline Requirements](https://cabforum.org/baseline-requirements/) (§6.2.7) require publicly trusted CAs to store root and issuing CA private keys in a cryptographic module validated to FIPS 140-2/3 Level 3 or an equivalent Common Criteria Protection Profile. This is not optional — a CA that stores its root key as a file on disk cannot be publicly trusted.

**How it works in practice:**

- The root key is generated inside the HSM during a formal [key ceremony](#key-ceremonies-and-quorum-authentication).
- The key is configured as non-exportable (or exportable only under wrap for backup to a second HSM).
- Signing operations (issuing certificates) are performed by the HSM internally — the private key never enters host memory.
- Access to the root key requires quorum authentication on enterprise HSMs (e.g., 3-of-5 smart cards).
- The root CA is typically kept **offline** (powered off and stored in a vault); only the issuing CA (also HSM-backed) is connected to the network.

### 2. Secure Boot key signing

[UEFI Secure Boot](https://github.com/ManiAm/secure-boot/blob/master/docs/01_secure_boot.md) keys (PK, KEK, db signing key) determine what software can boot on a platform. These keys are generated by the platform owner — the OEM, the enterprise, or you — and must be protected for the life of the product. If the db signing key leaks, an attacker can sign malicious bootloaders that the firmware will trust.

**Why an HSM matters:** Microsoft's [Secure Boot Key Creation and Management Guidance](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/windows-secure-boot-key-creation-and-management-guidance) recommends HSMs for OEM key management — a compromised build server cannot yield a copy of the signing key.

**How it works in practice:**

- For [custom Secure Boot](https://github.com/ManiAm/secure-boot/blob/master/docs/02_secure_boot_in_practice.md#custom-secure-boot-taking-ownership), the signing key is generated inside an HSM and used via PKCS#11 to sign bootloaders, kernels, and UEFI drivers.
- For Raspberry Pi, the [`rpi-sb-provisioner`](https://github.com/raspberrypi/rpi-sb-provisioner/blob/main/docs/hsm-support.md) signs secure boot artifacts using an HSM-held RSA-2048 key via PKCS#11.
- The public key is enrolled in firmware; the private key stays in the HSM.

### 3. Code and firmware signing

Build pipelines use HSMs to sign firmware and software images before distributing them to devices. Microsoft, Apple, and Linux distribution maintainers all use HSMs for their signing keys. If a firmware signing key is compromised, every device that trusts it is vulnerable to malicious updates.

**How it works in practice:**

- The signing key is generated inside the HSM and configured as non-exportable.
- The CI/CD pipeline calls the HSM via PKCS#11 to sign each build artifact.
- If the build server is compromised, the attacker can request signatures while they have access, but they cannot extract the key to use from somewhere else. Once the compromise is detected and the server is reclaimed, the attacker loses access to signing.

### 4. Financial services

Financial institutions use **payment HSMs** to protect the cryptographic keys that secure card transactions, PIN processing, and ATM networks. These are not the same as general-purpose HSMs — payment HSMs are certified to the [PCI PTS HSM standard](https://www.pcisecuritystandards.org/standards/pts-hardware-security-module-hsm/) (currently v5.0, published May 2026), which adds requirements specific to the payments industry on top of general cryptographic module security.

**What payment HSMs do:**

- **PIN processing:** Encrypt and translate PIN blocks as transactions move between banks, payment processors, and ATM networks. The plaintext PIN is never exposed outside the HSM.
- **Card verification:** Generate and verify card verification values (CVV/CVC) and dynamic authentication data for chip transactions.
- **Key injection:** Securely load encryption keys into ATMs and point-of-sale terminals before deployment.
- **Card production:** Personalize payment cards by injecting keys and data onto chip cards during manufacturing.

PCI PTS HSM v5.0 strengthened requirements for multi-tenant deployments (HSM-as-a-Service), post-quantum readiness, and lifecycle vulnerability management.

### 5. Government and defense

Government agencies and defense contractors handle classified and sensitive information that requires cryptographic protection validated to specific standards. The requirements vary by jurisdiction and classification level, but HSMs are a common denominator.

**Key requirements:**

- **FIPS 140-3 Level 3** is the baseline for U.S. federal cryptographic modules. NIST SP 800-171 (which applies to defense contractors handling Controlled Unclassified Information) requires the use of FIPS-validated cryptographic modules.
- **National Security Systems (NSS)** face stricter requirements. NSA's [CNSA 2.0](https://media.defense.gov/2022/Sep/07/2003071834/-1/-1/0/CSA_CNSA_2.0_ALGORITHMS_.PDF) suite mandates post-quantum algorithms (ML-KEM-1024, ML-DSA-87) for new NSS acquisitions by January 2027. HSMs used for NSS must have these algorithms within their FIPS 140-3 validation boundary — not just supported by firmware.
- **NIAP validation** (against approved Protection Profiles) is generally required for commercial products deployed in NSS, in addition to FIPS 140-3.

### 6. Cloud infrastructure

Cloud providers offer key management services that are themselves backed by HSMs. This means you can get HSM-grade protection without owning physical hardware — but with varying levels of control.

**Two tiers of cloud key protection:**

- **Software-backed keys:** Keys stored in the provider's infrastructure with software isolation. Lower cost, integrated with all cloud services. Example: AWS KMS default keys, Azure Key Vault Standard.
- **HSM-backed keys:** Keys generated and stored inside HSM hardware in the provider's data center. Higher cost, stronger isolation. Example: [Google Cloud KMS](https://cloud.google.com/kms/docs/algorithms) explicitly supports both `SOFTWARE` and `HSM` protection levels.

For organizations that need single-tenant, customer-managed HSM hardware in the cloud, providers offer dedicated HSM services — see [Cloud HSM](#4-cloud-hsm) in the implementations section above.

### 7. IoT and embedded manufacturing

When a factory produces thousands of IoT devices, each device needs a unique cryptographic identity — a key pair and certificate that prove "this is a real device, not a counterfeit." HSMs protect the master keys and signing infrastructure on the factory provisioning line.

**How factory provisioning works:**

- An HSM on the provisioning line holds the issuer key (or a key-derivation master). Per-device keys are either derived inside the HSM or generated inside the device's own secure element.
- If keys must be injected into the device (rather than generated on-device), the HSM wraps them using an encrypted channel (such as [SCP03](01_what_is_an_hsm.md#2-encrypted-sessions-scp03)) so that plaintext key material never appears on the factory floor.
- Each injection is verified with a challenge-response from the device's secure element and recorded in a tamper-evident audit log.

The devices themselves typically use **secure elements** (such as the Microchip ATECC608, sub-$2 per chip) or **TPMs** for on-device key storage — not full HSMs. The HSM protects the *issuer's* keys; the secure element protects the *device's* keys.

### 8. Blockchain and digital assets

Cryptocurrency exchanges, custodial wallet providers, and institutions managing digital assets use HSMs to protect the private keys that authorize blockchain transactions. A stolen signing key means stolen funds — there is no "revoke and re-issue" for a blockchain transaction.

**How it works in practice:**

- Signing keys (typically ECDSA secp256k1 or EdDSA Ed25519) are generated and stored inside the HSM. The HSM signs transactions internally; the key never leaves the hardware.
- Platforms like [Fireblocks Key Link](https://www.fireblocks.com/blog/enterprise-digital-asset-security-fireblocks-thales) integrate with customer-owned Thales Luna HSMs — the platform routes signing requests to the HSM, but never holds the private key.
- Both **hot** (online, automated) and **cold** (air-gapped, offline) signing workflows are supported. Cold signing moves unsigned transactions to an air-gapped HSM via USB or secure file transfer.


## Key Ceremonies and Quorum Authentication

All of the use cases above rely on the same foundation: a private key lives inside an HSM, cryptographic operations happen inside the HSM hardware, and the key never leaves the hardware boundary. The HSM handles the *security* of the key once it exists.

But there is a question the HSM itself cannot answer: **how do you know the key was generated correctly in the first place?** Was it really created inside the HSM and not on someone's laptop? Was it configured as non-exportable? Did the right people authorize it? Could anyone have made a copy before the policy was locked down?

If a root CA key is generated carelessly — wrong machine, wrong settings, no witnesses — the entire trust hierarchy built on top of it is compromised, and no one may discover the mistake until it is too late.

The answer is a **key ceremony**: a scripted, witnessed, and recorded event that proves a high-value key was generated inside an HSM, under controlled conditions, by authorized personnel.

### Why key ceremonies exist

A key ceremony is not just a best practice — for certain keys, it is a requirement. The CA/Browser Forum Baseline Requirements (§6.1.1.1) require that CA root key pairs be generated "in a physically secured environment" by "personnel in Trusted Roles under the principles of multiple person control and split knowledge," and that the CA "log the activity." Public CAs must be able to prove, years later, that the key was generated properly.

One of the most visible examples is [ICANN's root zone DNSSEC key ceremony](https://www.iana.org/dnssec/ceremonies) — the process for generating and managing the keys that sign the DNS root zone. ICANN publishes the full ceremony scripts, audit camera footage, and logs for every ceremony, making the entire process publicly verifiable.

<img src="../pics/key-ceremony-room.png" alt="ICANN Root KSK Ceremony — participants, witnesses, and auditors in the ceremony room with the secured cage and safes visible on the right" width="800">

*An ICANN Root DNSSEC KSK Ceremony. Participants follow a printed script while audit cameras record every step. The metal cage on the right houses the safes containing the HSMs and credential smart cards. (Photo courtesy of [IANA](https://www.iana.org/dnssec/ceremonies))*

### Roles in a key ceremony

A ceremony separates duties across multiple people so that no single individual controls the entire process:

| Role | Responsibility |
|------|---------------|
| **Ceremony Administrator** | Reads the script aloud step by step and executes the commands. Does not write the script. |
| **Key custodians** (multiple) | Each holds one share of the HSM access credentials (e.g., one smart card out of five, with three required). No single custodian can activate the HSM alone. |
| **Internal Witness** | Follows along with the script, confirms each step was performed correctly, and records any deviations. |
| **External Auditor** | An independent third party who verifies the ceremony meets policy requirements. May review video recordings instead of attending in person. |
| **Recorder** | Captures video of the entire ceremony and maintains a written log with timestamps. |

### The ceremony process

The specifics vary by organization, but the general flow follows the same structure:

**Before the ceremony:**
- The script is written, reviewed by someone who did not write it, and frozen days before the event. No changes are made in the room — if a problem is found, the ceremony stops.
- The full script is rehearsed on non-production HSMs with the same people who will perform the production ceremony.
- The room is physically secured with an access log and cameras.

**During the ceremony:**

<img src="../pics/key-ceremony-cameras-safes.png" alt="ICANN key ceremony audit camera views — ceremony room, working area, and the two safes inside the secured cage" width="900">

*Audit camera views from an ICANN ceremony. Top: the ceremony room. Bottom left: the Ceremony Administrator working through the script. Bottom right: the cage with Safe 1 (HSM equipment) and Safe 2 (credential smart cards). (Source: [IANA ceremony records](https://www.iana.org/dnssec/ceremonies))*

```
1. Verify the HSM is authentic (check serial numbers, tamper-evident seals
   against records from the acceptance test)
2. The ceremony administrator reads each step aloud
3. Key custodians present their shares to activate the HSM
   (e.g., 3-of-5 smart cards + PINs)
4. Generate the key pair inside the HSM
5. Record the public key fingerprint — a SHA-256 hash of the
   public key's encoded form (the DER-encoded SubjectPublicKeyInfo
   structure). This fingerprint is announced to all witnesses and
   becomes the reference for every later artifact
6. Create and sign the root certificate; verify it contains the
   correct public key fingerprint
7. Create encrypted backups of the key to a second HSM (the key
   is "wrapped" — encrypted with a transport key — so it is never
   exposed in plaintext during the transfer)
8. Verify the backups by restoring to a test partition
9. Seal all physical materials (smart cards, backup tokens) in
   tamper-evident bags and record bag serial numbers
10. All participants sign the ceremony log
```

**After the ceremony:**
- The signed log, video recording, public key fingerprint, and certificate are archived.
- The root certificate is published (for a CA) or enrolled in firmware (for Secure Boot PK).
- The private key remains inside the HSM — it never existed anywhere else.

> **Key point:** The public key *fingerprint* is the anchor for the entire ceremony. Every artifact — the CSR, the self-signed certificate, any cross-signed certificates — must be verified against this fingerprint. A certificate fingerprint alone is not sufficient, because the same public key produces different certificate fingerprints depending on the certificate's metadata. The fingerprint of the public key itself is the invariant.

### Quorum authentication (M-of-N)

A key ceremony uses quorum access to *activate* the HSM. But enterprise HSMs also support quorum authentication for **ongoing operations** — not just the initial ceremony. The core idea is simple: instead of trusting any single person with full control, the HSM requires a group of people to agree before it will perform a sensitive action.

The HSM is configured so that certain sensitive operations (generating a root key, changing security policies, exporting a wrapped key) require **M-of-N authorization** — meaning M people out of a larger group of N must each present their credentials before the HSM will proceed. For example, 3 of 5 designated operators must present their smart cards. This means:

- No single person can authorize the protected operation alone.
- If one custodian is unavailable or compromised, the operation is still possible (and still safe) as long as M others are present.
- An attacker would need to compromise M separate people (and their smart cards and PINs) to authorize the operation.

ICANN's root zone ceremony, for example, requires 3 of 7 Crypto Officer shares to activate the HSM.

> **Note:** The YubiHSM 2 also supports M-of-N secret sharing, but this is a different mechanism — multiple custodians reconstruct a backup wrapping key using the YubiHSM Manager software tool. It does not require multiple operators for each signing operation. Enterprise HSMs (Thales Luna, Entrust nShield) provide true per-operation quorum authorization enforced in hardware.


## TPM and HSM: Complementary Layers

### What is a TPM?

A TPM (Trusted Platform Module) is a small security chip attached to — or embedded in — an individual computer, server, or IoT device. It is a dedicated cryptoprocessor that generates and stores device-bound keys, records what software booted (using Platform Configuration Registers, or PCRs), and can cryptographically prove the device's identity and boot state to a remote verifier — a process called **attestation**. In practice, TPMs protect disk encryption keys (BitLocker, LUKS), enable secure sign-in (Windows Hello), and provide hardware-backed boot integrity measurement.

TPMs come in several forms: a **discrete chip** (dTPM) soldered to the motherboard (e.g., Infineon SLM 9670), **firmware** running in a trusted execution environment on the main processor (fTPM in ARM TrustZone or Intel CSME), **virtual** instances provided by a hypervisor to a VM (vTPM), or **software** implementations for testing.

> For a deep dive into TPM architecture, commands, and attestation, see the [TPM project](https://github.com/ManiAm/TPM).

### Why they look similar at first

[NIST](https://csrc.nist.gov/pubs/ir/8320/final) classifies a TPM as a special type of HSM — and at first glance, the two look alike. Both are dedicated hardware modules that:

- Generate cryptographic keys inside the hardware
- Store private keys so they never leave the device
- Perform signing, encryption, and decryption without exposing key material to the host
- Resist physical tampering (to varying degrees, depending on the device and certification level)

So a natural question arises: **"If each device already has a TPM that generates and protects keys in hardware, why do we also need an HSM?"**

The answer is that despite the surface similarities, TPMs and HSMs are designed for fundamentally different purposes, operate at different scales, and differ significantly in their internal architecture.

### How they differ

| | TPM | HSM |
|---|---|---|
| **Primary purpose** | Prove that **this device** is genuine and untampered (platform identity and attestation) | Protect **organizational keys** (CA roots, signing keys, encryption keys) from everyone — including system administrators |
| **Scope** | Bound to **one platform** — the device it is installed in or running on | **Shared** — serves multiple applications, servers, and teams across an organization |
| **Location** | On the device itself — soldered to the motherboard, embedded in processor firmware, or virtualized by a hypervisor | Separate from the devices it serves — a USB device plugged into a build server, a rack-mount appliance in a data center, or a cloud-hosted service |
| **Cost** | $2–$25 for a discrete chip; effectively free for firmware TPMs (fTPM) | $650 (YubiHSM 2) to $60,000+ (enterprise network HSM), or $1,100+/month (cloud HSM) |
| **Key capacity** | Limited — a few persistent key slots in NV storage (typically 3–7 RSA-2048 keys on a discrete TPM with ~7 KB NV memory). The TPM can manage additional keys by wrapping them to external storage and loading them on demand via `TPM2_Load` | Dozens to thousands — 256 slots on the YubiHSM 2 (128 KB storage), up to hundreds of thousands on enterprise models with 64 MB+ internal memory |
| **Performance** | Slow — a discrete TPM takes 500 ms–2 s for an RSA-2048 signature. Optimized for platform security, not throughput | From ~13 ECC P-256 sig/s (YubiHSM 2) to 22,000 sig/s (Thales Luna A790). Designed for sustained cryptographic workloads |
| **Processor** | Small security microcontroller — ARM Cortex-M class (e.g., ARM SC300) or legacy 8-bit controllers (MCS-251 derivatives) on older designs | Ranges from security microcontrollers (USB HSMs use similar chip families) to multi-core application processors with dedicated cryptographic accelerators (enterprise HSMs) |
| **Internal software** | Fixed firmware implementing the TCG command set — a single-purpose embedded system that accepts only predefined TPM2 commands (FIPS certifications label it an "operating system," but it is effectively fixed firmware) | Security-focused OS (proprietary or custom RTOS) supporting multiple interfaces (PKCS#11, JCE, vendor APIs). Enterprise models can host user-deployed application code inside the HSM boundary |
| **Programmability** | None — fixed command set defined by the [TCG TPM 2.0 specification](https://trustedcomputinggroup.org/resource/tpm-library-specification/). No user code runs on the TPM | Varies — fixed firmware on USB HSMs (YubiHSM 2) to fully programmable on enterprise models (e.g., Entrust nShield CodeSafe allows custom code inside the security boundary) |
| **High availability** | None — if the device fails, its non-duplicable TPM keys (like the EK) are lost | Clustering and replication across multiple units (enterprise); multi-AZ failover (cloud HSMs) |
| **Backup and recovery** | Limited — some keys (EK) are non-duplicable by design. Other keys can be exported with `TPM2_Duplicate` only if created without the `fixedTPM` attribute | Built-in — wrapped key export to secondary HSMs, encrypted backup tokens, cross-data-center replication |
| **Multi-user access** | Single device, single owner | Partitioned — multiple teams or applications share one HSM with isolated key namespaces and independent access policies |
| **What it does** | Protects PCR state, provides attestation evidence, seals secrets to platform state | Signs firmware, issues certificates, protects root-of-trust keys for the organization |

> **Note:** USB HSMs like the YubiHSM 2 sit closer to TPMs in terms of hardware complexity — the YubiHSM 2 uses the same [Infineon SLE78 chip family](01_what_is_an_hsm.md#the-security-controller) as many security microcontrollers. The processor and software distinctions above are most pronounced when comparing TPMs with enterprise network HSMs.

### Practical example: Secure Boot and Measured Boot

The clearest example of HSM and TPM working in the same system is the combination of **Secure Boot** and **Measured Boot** — two independent mechanisms that operate side by side during the boot process, each solving a different problem.

- **[Secure Boot](https://github.com/ManiAm/secure-boot/blob/master/docs/01_secure_boot.md)** is a UEFI firmware feature that prevents unauthorized code from running at boot time. The firmware checks the digital signature of each boot component (bootloader, kernel, drivers) against trusted public keys stored in firmware variables (PK, KEK, db). If a signature is invalid or missing, the firmware refuses to execute that component. Secure Boot answers the question: *"Is this code authorized to run?"*

- **[Measured Boot](https://github.com/ManiAm/TPM/blob/master/docs/01-TPM-intro.md#measured-boot-and-device-health)** is a separate process where the firmware computes a cryptographic hash of each boot component and records it in the TPM's Platform Configuration Registers (PCRs). The TPM does not judge the measurements — it simply accumulates them. After boot, a remote server can ask the TPM to sign these measurements (an attestation quote), proving what software actually ran on that device. Measured Boot answers a different question: *"Can you prove what actually booted?"*

The HSM is involved at **build time** — it protects the signing key used to sign the firmware (see [Secure Boot key signing](#2-secure-boot-key-signing) above). The TPM is involved at **boot time and after** — it records and attests to what booted on each device.

<img src="../pics/HSM-TPM.png" alt="segment" width="950">

**What each one contributes:**

| | HSM | TPM |
|---|---|---|
| **When** | Build time — before deployment | Boot time and after — on each device |
| **Where** | Your build infrastructure (one for the whole organization) | Inside each individual device (one per device) |
| **What it does** | Protects the signing key so only your build pipeline can produce trusted firmware | Records what booted and signs attestation evidence so a remote server can verify it |
| **What breaks without it** | A compromised build server leaks the signing key — an attacker can sign malware permanently | A compromised device can lie about what it booted — an attacker can hide a rootkit |

> **Note:** Secure Boot and Measured Boot are complementary but independently useful. Secure Boot works without an HSM or a TPM — the firmware can verify signatures using keys enrolled from any source. However, protecting the signing keys in an HSM and attesting the boot state via a TPM provides the strongest end-to-end chain of trust from build infrastructure to device boot.



## References

**Standards and specifications**

- [FIPS 140-3 — Security Requirements for Cryptographic Modules](https://csrc.nist.gov/pubs/fips/140-3/final) (NIST, 2019)
- [FIPS 140-3 — CMVP Validated Modules](https://csrc.nist.gov/projects/cryptographic-module-validation-program/validated-modules) — search for FIPS-validated HSM products
- [PKCS#11 — Cryptographic Token Interface Standard](https://docs.oasis-open.org/pkcs11/pkcs11-base/v3.0/pkcs11-base-v3.0.html) (OASIS, v3.0)
- [NIST SP 800-133 — Recommendation for Cryptographic Key Generation](https://csrc.nist.gov/pubs/sp/800/133/r2/final)
- [NIST IR 8320 — Hardware-Enabled Security](https://csrc.nist.gov/pubs/ir/8320/final) — NIST guidance on layered platform security using TPMs and HSMs together

**Vendor documentation**

- Yubico — [YubiHSM 2 Technical Data Sheet](https://docs.yubico.com/hardware/yubihsm-2/datasheet/_static/YubiHSM_2_Technical_Data_Sheet.pdf), [User Guide](https://docs.yubico.com/hardware/yubihsm-2/hsm-2-user-guide/hsm2-intro-overview.html), and [OpenSSL Integration Guide](https://docs.yubico.com/hardware/yubihsm-2/hsm-2-user-guide/hsm2-openssl-yubihsm2.html)
- Yubico — [YubiHSM 2 Product Page](https://www.yubico.com/product/yubihsm-2/) (specifications, SDK downloads)
- Raspberry Pi — [`rpi-sb-provisioner` HSM Support](https://github.com/raspberrypi/rpi-sb-provisioner/blob/main/docs/hsm-support.md) — HSM integration for Pi secure boot
- Microsoft — [Secure Boot Key Creation and Management Guidance](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/windows-secure-boot-key-creation-and-management-guidance) — PK generation options, HSM recommendations for OEMs
- Nitrokey — [Nitrokey HSM 2 Product Page](https://shop.nitrokey.com/shop/nkhs2-nitrokey-hsm-2-7) — open-hardware USB HSM alternative

**Software and tools**

- [SoftHSM2](https://github.com/opendnssec/SoftHSMv2) — software-only PKCS#11 token for development and testing
- [p11-kit](https://p11-glue.github.io/p11-glue/p11-kit.html) — PKCS#11 module registry and proxy
- [OpenSC](https://github.com/OpenSC/OpenSC) — PKCS#11 middleware for smart cards and tokens
- [pkcs11-provider](https://github.com/latchset/pkcs11-provider) — OpenSSL 3 provider for PKCS#11 tokens
- [yubihsm-shell](https://developers.yubico.com/yubihsm-shell/) — CLI and connector for YubiHSM 2
- [AWS CloudHSM Documentation](https://docs.aws.amazon.com/cloudhsm/latest/userguide/) — cloud-hosted HSM setup, performance, and pricing

**Further reading**

- [PKCS#11 Explained — Slots, Sessions, Mechanisms and Key Attributes](https://safeguard.sh/resources/blog/pkcs-11-explained-the-cryptoki-api-for-hsms-and-tokens-slots-sessions-mechanisms-and-key-attribute-pitfalls) — deep dive into the PKCS#11 API
- [PKI Zero to Hero — HSMs and Key Ceremonies](https://pkizerotohero.com/handbook/hsm-and-key-ceremonies/) — beginner-friendly explanation of HSMs, FIPS levels, ceremony roles, and quorum
- [OWASP — Key Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Key_Management_Cheat_Sheet.html) — key generation, distribution, storage, and rotation best practices
- [TPM vs HSM — CyArt Academy](https://academy.cyart.io/compare/tpm-vs-hsm) — side-by-side comparison of TPM and HSM roles
- [HSM vs TPM — Entrust Blog](https://www.entrust.com/blog/2025/09/hsm-vs-tpm) — enterprise perspective on when to use each
- [HSM Comparison (2025)](https://b0ryubblocgevza6.public.blob.vercel-storage.com/public/77d59679-6d94-4469-88c0-6fb419cce92a/HSM-Comparison-v2.00%20(1)-1.pdf) — detailed comparison of HSM products including YubiHSM 2, Thales, Entrust, and Utimaco

---

[← Previous: What Is an HSM?](01_what_is_an_hsm.md) · [Next: Platform Integrity Keys →](03_hsm_platform_integrity_keys.md)
