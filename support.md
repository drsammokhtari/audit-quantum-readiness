# Support

Where post-quantum support landed in common libraries and servers. These are starting points for the Dependencies surface and for migration blockers. Support moves fast: confirm every row against the pinned version's own documentation or changelog before you rely on it, and treat a row you cannot confirm as unknown.

## Names

| Purpose | Name | Notes |
| --- | --- | --- |
| TLS 1.3 hybrid key exchange | `X25519MLKEM768` | Codepoint `0x11EC`. The default target. |
| TLS 1.3 hybrid key exchange | `SecP256r1MLKEM768`, `SecP384r1MLKEM1024` | For stacks that need NIST curves in the classical half. |
| SSH key exchange | `mlkem768x25519-sha256` | The default target. |
| SSH key exchange | `sntrup761x25519-sha512` | Pre-standard hybrid. Better than classical, still `flagged`: move to the ML-KEM one. |
| Signatures | `ML-DSA-44`, `ML-DSA-65`, `ML-DSA-87` | FIPS 204. Default target `ML-DSA-65`. |
| KEM | `ML-KEM-512`, `ML-KEM-768`, `ML-KEM-1024` | FIPS 203. Default target `ML-KEM-768`. |
| Draft names | `X25519Kyber768Draft00`, `kyber*`, `dilithium*` | Do not interoperate with the final standards. |

A policy that follows CNSA 2.0 requires `ML-KEM-1024` and `ML-DSA-87`. If the repo or the user names such a policy, use those parameter sets as the targets and say so in the report.

## Key exchange

| Stack | Hybrid ML-KEM support | How it is set |
| --- | --- | --- |
| OpenSSL | 3.5 and later, native. Earlier 3.x only through `oqs-provider`. | Groups list: `X25519MLKEM768:X25519`. |
| BoringSSL, AWS-LC | Supported in current releases. | Groups / curves list in the embedding application. |
| Go `crypto/tls` | 1.24 and later, on by default when `CurvePreferences` is unset. | `CurvePreferences: []tls.CurveID{tls.X25519MLKEM768, tls.X25519}`. An explicit list written before 1.24 turns the default off. |
| Rust `rustls` | With the `aws-lc-rs` provider in recent releases. | Provider's key-exchange group list. |
| Java | ML-KEM and ML-DSA APIs from JDK 24. TLS hybrid groups arrive later: check the JDK release notes. BouncyCastle JSSE supports hybrids earlier. | `jdk.tls.namedGroups`. |
| Node.js | Follows the bundled OpenSSL. Releases built on OpenSSL 3.5 can negotiate it. | `ecdhCurve` option. |
| Python `ssl` | Follows the linked OpenSSL. | `SSLContext.set_ecdh_curve` / `set_groups` where the Python version has it. |
| nginx | When built against OpenSSL 3.5 or later (or BoringSSL / AWS-LC). | `ssl_ecdh_curve X25519MLKEM768:X25519;` |
| Apache httpd | When built against OpenSSL 3.5 or later. | `SSLOpenSSLConfCmd Groups X25519MLKEM768:X25519` |
| HAProxy | When built against OpenSSL 3.5 or later, or AWS-LC. | `ssl-default-bind-curves X25519MLKEM768:X25519` |
| Envoy | BoringSSL build. | `ecdh_curves` in the TLS context. |
| OpenSSH | `mlkem768x25519-sha256` from 9.9, the default from 10.0. `sntrup761x25519-sha512` from 8.5, default from 9.0. | `KexAlgorithms` in `sshd_config` and `ssh_config`. |
| Go `x/crypto/ssh`, `paramiko`, `libssh`, `JSch` | Varies by release. | The library's key-exchange list. |
| Cloud load balancers and CDNs | Offered through named TLS policies, per provider and per product. | The policy name in IaC. Read the provider's policy table for the pinned provider version. |
| WireGuard | None. | Add a `PresharedKey` per peer. |

The image decides the system library. A Dockerfile `FROM` on a distribution release older than its first OpenSSL 3.5 or OpenSSH 9.9 package is a blocker for everything in that container that uses the system library.

## Signatures and certificates

| Use | ML-DSA status | Stopgap |
| --- | --- | --- |
| Private CA (OpenSSL 3.5, step-ca, Vault PKI, EJBCA, cloud private CA) | Varies. OpenSSL 3.5 can issue and verify ML-DSA certificates. Check the CA product and every verifier. | RSA-3072 or P-384 |
| Public web PKI leaf certificates | Not issued by public CAs. Browsers do not verify ML-DSA chains. | P-384 or RSA-3072 leaf. Hybrid key exchange still protects the traffic. |
| TLS client and server authentication inside one organization | Possible when both ends run a stack with ML-DSA in TLS (OpenSSL 3.5). | RSA-3072 or P-384 |
| SSH host and user keys | OpenSSH has no ML-DSA key type. | `ecdsa-sha2-nistp384` or RSA-3072 with `rsa-sha2-512`. Ed25519 is `flagged` under this skill's classes. |
| JWT / JWS | `ML-DSA-44/65/87` are defined in JOSE drafts. Library support is partial. | `ES384`, or `RS`/`PS` with a 3072-bit key |
| Container and artifact signing (cosign, Notation, GPG, package signing) | Varies by tool and by verifier. | P-384 or RSA-3072 keys |
| Cloud KMS signing keys | Some providers offer ML-DSA key specs. Check the provider version pinned in IaC. | `ECC_NIST_P384`, `RSA_3072` or the provider's equivalents |
| HSMs | Firmware-dependent. | RSA-3072 or P-384 |

A signature migration has two sides. The verifier must accept the new algorithm before the signer uses it, and the old algorithm stays accepted until everything signed with it has expired or been re-signed.
