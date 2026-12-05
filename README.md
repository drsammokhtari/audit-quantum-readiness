# audit-quantum-readiness

An agent skill that audits a codebase for post-quantum readiness, then offers to open the migration PRs.

It finds every place a repo uses public-key cryptography, classifies each use, and writes a prioritized plan. It changes nothing until you say yes.

## What it does

1. **Inventory.** Searches seven surfaces: key exchange, signatures, certificates, TLS config, SSH config, dependencies, and infrastructure as code.
2. **Report.** Writes `audit-quantum-readiness/report.md` in your repo: findings with `file:line`, a dependency support table, and a plan ordered key exchange first, authentication second.
3. **Ask.** Stops and asks whether to open migration PRs.
4. **Migrate, only on yes.** One PR per plan item:
   - Key exchange: TLS 1.3 with hybrid `X25519MLKEM768`, SSH with `mlkem768x25519-sha256`. Classical-only fallbacks are dropped only with evidence that every peer supports the hybrid.
   - Authentication: CA roots and intermediates, leaf certificates, code and artifact signing keys, and SSH host and user keys move to ML-DSA. Where ML-DSA is not supported yet, RSA-3072 or P-384 is used as a stopgap and the item stays open.

## How findings are classified

| Class | Algorithms |
| --- | --- |
| `pq` | ML-KEM, ML-DSA, SLH-DSA |
| `hybrid` | Classical combined with ML-KEM or ML-DSA |
| `stopgap` | NIST P-384, or RSA 3072 bits or more, named explicitly |
| `flagged` | Everything else, including anything left to a library default |

A `stopgap` is acceptable for signatures only. A P-384 key exchange can still be recorded today and decrypted later, so it is migrated with the flagged ones.

## Install

With the [skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add drsammokhtari/audit-quantum-readiness
```

Or by hand, for Claude Code:

```bash
git clone https://github.com/drsammokhtari/audit-quantum-readiness
```

```bash
cp -R audit-quantum-readiness/skills/audit-quantum-readiness ~/.claude/skills/
```

For another agent, copy the same folder into that agent's skills folder (for example `~/.agents/skills/` or `~/.cursor/skills/`).

## Use

Open your repo in the agent and run:

```
/audit-quantum-readiness
```

Pass a path to audit a different folder: `/audit-quantum-readiness path/to/repo`.

If your organization follows a policy such as CNSA 2.0, say so in the same message. The skill then targets ML-KEM-1024 and ML-DSA-87 instead of the defaults, ML-KEM-768 and ML-DSA-65.

## What it will not do

- Change a file before you answer the question in step 3.
- Open a private key. It reads algorithms from certificates and public keys, and reports the path of any private key tracked in git.
- Generate, rotate, or revoke real keys or certificates. Each PR carries a runbook for the steps that are yours.
- Merge a PR or push to your default branch.

## Limits

- It reads the repo. It does not probe live endpoints, and it cannot see keys held in an HSM or KMS, or peers outside the repo. The report lists these under "Not checked".
- `references/support.md` records where post-quantum support landed in common libraries and servers. Support changes quickly, so the skill is told to confirm each row against the documentation of the version you pin. Corrections are welcome as pull requests.
- Symmetric ciphers and hashes are out of scope, apart from a note on AES-128 and hashes under 256 bits.
- The audit is a starting point for an engineering plan. It is not a compliance attestation.

## Files

Everything the agent uses is in `skills/audit-quantum-readiness/`.

| File | Holds |
| --- | --- |
| `SKILL.md` | The audit steps and the classes |
| `references/surfaces.md` | Search patterns for each surface |
| `references/support.md` | Algorithm names and library support |
| `references/report-template.md` | The report layout |
| `references/migrate.md` | The migration steps, read only after you say yes |

## License

Apache-2.0. See [LICENSE](LICENSE).
