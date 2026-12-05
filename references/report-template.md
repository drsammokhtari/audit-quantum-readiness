# Report template

Write `audit-quantum-readiness/report.md` with these sections, in this order. Keep every heading even when a section is empty; write "None." under it.

```markdown
# Post-quantum readiness audit

- Repo: {name} at commit {short sha}
- Date: {YYYY-MM-DD}
- Target parameter sets: {ML-KEM-768 and ML-DSA-65, or the policy the user named}

## Summary

| Surface | pq | hybrid | stopgap | flagged |
| --- | --- | --- | --- | --- |
| Key exchange | | | | |
| Signatures | | | | |
| Certificates | | | | |
| TLS config | | | | |
| SSH config | | | | |
| Dependencies | | | | |
| Infrastructure as code | | | | |

{Two or three sentences: the largest exposure, and what the first plan item fixes.}

## Findings

| ID | Location | Surface | Use | Algorithm | Class | Set by |
| --- | --- | --- | --- | --- | --- | --- |
| F-01 | `path/file.ext:12` | TLS config | key exchange | X25519, P-256 | flagged | repo config |
| F-02 | `path/file.ext:40` | Signatures | signature | RSA-2048 | flagged | library default |

## Searched with no findings

- {Surface}: {patterns and files searched}. Nothing matched.

## Dependencies

| Library or runtime | Pinned version | ML-KEM | ML-DSA | Source checked |
| --- | --- | --- | --- | --- |
| | | yes / no / unknown | yes / no / unknown | {doc or changelog URL} |

## Plan

### 1. Key exchange

| Item | Findings | Target | Blocker | Peers that must support it |
| --- | --- | --- | --- | --- |
| P-01 | F-01 | TLS 1.3, `X25519MLKEM768` then `X25519` | none | browsers, partner API clients |

### 2. Authentication

| Item | Findings | Target | Blocker | Peers that must support it |
| --- | --- | --- | --- | --- |
| P-02 | F-02 | ML-DSA-65, or RSA-3072 stopgap | signing library has no ML-DSA | token verifiers in services A and B |

### 3. Everything else

| Item | Findings | Target | Blocker | Peers that must support it |
| --- | --- | --- | --- | --- |

## Not checked

- {Live endpoints, keys held in an HSM or KMS, peers outside the repo, private keys that were not opened.}
- {Symmetric or hash notes: AES-128, hashes under 256 bits.}

## Migration log

| Item | PR | Status |
| --- | --- | --- |
```

Rules:

- One row per finding. Do not merge two locations into one row.
- `Set by` is one of: `repo code`, `repo config`, `library default`, `platform default`.
- `Source checked` is the page you read for that version. Write `unknown` in the support columns if you could not confirm.
- The `Migration log` stays empty until `migrate.md` runs.
