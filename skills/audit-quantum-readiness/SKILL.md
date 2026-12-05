---
name: audit-quantum-readiness
description: Audit a codebase for post-quantum readiness — inventory every public-key use (key exchange, signatures, certificates, TLS and SSH config), report a prioritized plan, then offer migration PRs to ML-KEM and ML-DSA. Use when the user asks for a post-quantum, PQC, quantum-safe or crypto-agility audit, or a harvest-now-decrypt-later review.
argument-hint: "[repo path, default: cwd]"
---

Take an **inventory** of every place the target repo uses public-key cryptography, classify each use, and report a prioritized plan. The audit is read-only: no file in the repo changes until the user says yes in step 4.

Symmetric ciphers and hashes are out of scope, except to note AES-128 or a hash under 256 bits in the report's last section.

## Artifact root

Create `audit-quantum-readiness/` in the repo root first. The report is `audit-quantum-readiness/report.md`. Nothing else is written during the audit, and the folder stays out of every migration PR.

## Classes

Every public-key use gets exactly one class:

| Class | Algorithms |
| --- | --- |
| `pq` | ML-KEM (FIPS 203), ML-DSA (FIPS 204), SLH-DSA (FIPS 205) |
| `hybrid` | A classical algorithm combined with ML-KEM or ML-DSA (`X25519MLKEM768`, `SecP256r1MLKEM768`, `mlkem768x25519-sha256`) |
| `stopgap` | NIST P-384, or RSA with a modulus of 3072 bits or more, named explicitly in code or config |
| `flagged` | Everything else: P-256, P-521, X25519, X448, Ed25519, Ed448, RSA under 3072, finite-field DH, DSA, ElGamal, pre-standard Kyber, Dilithium and `sntrup761` names, and any use whose algorithm is left to a library default |

- `stopgap` is acceptable for signatures only. A `stopgap` key exchange is still exposed to harvest now, decrypt later, so it migrates with the `flagged` ones.
- A default is `flagged` even when the library's current default is good, because the next person to read the config cannot see it. The plan item is to pin it.
- Pre-standard names (`X25519Kyber768Draft00`, `kyber768`, `dilithium3`) are `flagged`: they do not interoperate with the final standards.

## Steps

### 1. Inventory

Search each surface below with the patterns in [surfaces.md](references/surfaces.md). Read the file at every hit; a grep match alone is not a finding. Skip vendored and generated trees (`node_modules`, `vendor`, `dist`, `build`, `.git`) except to read a dependency's version.

- **Key exchange** — TLS groups and curves, SSH `KexAlgorithms`, ECDH/DH calls, KEM calls, VPN and mesh config, JWE key-agreement algorithms.
- **Signatures** — sign and verify calls, JWT/JWS `alg` values, code and artifact signing, commit signing config.
- **Certificates** — certificate and CSR generation, checked-in certs and public keys, CA and issuer config, pinned keys.
- **TLS config** — web servers, proxies, load balancers, ingress, service mesh, language TLS options, minimum version, cipher and group lists.
- **SSH config** — server and client config, host and user key types, `authorized_keys`, `known_hosts`, key generation in scripts and CI.
- **Dependencies** — each crypto and TLS library with its pinned version, and whether that version supports ML-KEM and ML-DSA.
- **Infrastructure as code** — Terraform, CloudFormation, Helm, Kubernetes manifests, Dockerfiles, CI workflows: KMS key specs, TLS policies, generated keys.

Never open a private key. Read a certificate's or public key's algorithm with `openssl x509 -noout -text`, `openssl pkey -pubin -noout -text` or `ssh-keygen -l -f`. If a private key is tracked in git, record its path as a finding without reading it.

For what a library or server version supports, start from [support.md](references/support.md), then confirm against that version's own documentation or changelog. Do not answer from memory.

Record each finding as: `file:line`, surface, use (key exchange or signature), algorithm and size, class, and whether the algorithm is set in this repo or inherited from a default.

**Done when** every surface above has either findings or a line saying what you searched for and that nothing matched, and every finding has a class.

### 2. Report

Write `audit-quantum-readiness/report.md` from [report-template.md](references/report-template.md). The plan lists every `flagged` finding and every `stopgap` key exchange, in this order:

1. Key exchange. Recorded traffic can be decrypted later, so this is first.
2. Authentication: CA roots and intermediates, leaf certificates, code and artifact signing keys, SSH host and user keys.
3. Everything else.

Within a group, order by exposure: internet-facing before internal, long-lived data and long-lived keys before short-lived.

**Done when** every `flagged` finding and every `stopgap` key exchange appears in exactly one plan item, and every plan item names its finding rows, target algorithm, blocker, and peers.

### 3. Present

Give the user the summary counts, the plan, and the path to the report.

### 4. Ask

Ask: "Do you want me to start opening PRs to migrate from classical to post-quantum crypto?" Stop here until the user answers.

On yes, read [migrate.md](references/migrate.md) and follow it, taking algorithm names and config syntax from [support.md](references/support.md). On no, end.
