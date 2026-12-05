# Migrate

Runs only after the user said yes in step 4 of `SKILL.md`. Work the plan in `audit-quantum-readiness/report.md` top to bottom. Use [support.md](support.md) for algorithm names and config syntax, confirmed against the pinned version's documentation.

## Rules for every PR

- One PR per plan item, on its own branch from the default branch. Do not merge, and do not push to the default branch.
- Open the PR with the host's CLI (`gh`, `glab`). If none is available or authenticated, push the branch and give the user the compare URL.
- A PR changes code and configuration. Generating, rotating, or revoking real keys and certificates is the owner's job: write it as a numbered runbook in the PR body.
- Before changing an algorithm name, confirm the pinned library or server version accepts it. If it does not, the PR upgrades the dependency first, or the item is marked blocked in the report.
- Run the repo's tests and any TLS or SSH handshake check the repo has. Put the output in the PR body. If nothing in the repo exercises the changed handshake, say so and give the command the owner can run against a deployed endpoint:
  - TLS: `openssl s_client -connect host:443 -groups X25519MLKEM768 </dev/null` (OpenSSL 3.5 or later), then read the negotiated group.
  - SSH: `ssh -vv -o KexAlgorithms=mlkem768x25519-sha256 host exit`, then read the `kex: algorithm` line.
- The PR body has: the finding rows it closes, what changed, the peers that must be upgraded before or with it, test output, the owner's runbook, and how to roll back.
- After each PR, add its link and status to the report's Migration log.

## 1. Key exchange first

- **TLS** — TLS 1.3 with the hybrid group `X25519MLKEM768`, set through library upgrades or config. Put a classical group after it in the preference list. Raise the minimum version to 1.3 only with the same evidence a dropped fallback needs.
- **SSH** — `mlkem768x25519-sha256` first in `KexAlgorithms`, on servers and clients.
- **Defaults** — where the upgraded library negotiates the hybrid by default, still write the group list explicitly, so the next audit can read it.
- **Draft names** — replace `X25519Kyber768Draft00` and other pre-standard names with the final ones.
- **Fallbacks** — a classical-only fallback stays unless there is evidence every peer supports the hybrid: a client inventory, handshake logs, or the user's statement. With evidence, drop it in the same PR and cite the evidence. Without it, keep the fallback and add a "drop classical fallback" item to the plan naming the peers to check.
- **No hybrid available** — where the protocol has none (WireGuard), apply the mitigation in `support.md` and keep the item open.

**Done when** every key-exchange plan item has a PR or a blocker written in the report.

## 2. Authentication next

Start this as soon as key exchange is done; do not leave it for a later run.

Move each to ML-DSA: CA roots and intermediates, leaf certificates, code and artifact signing keys, SSH host and user keys.

Where the library, CA, signing tool, or a verifier does not support ML-DSA yet, use RSA-3072 or P-384 as a stopgap. Write the reason in the PR body and keep the item open in the plan with what must ship before it can move to ML-DSA.

Order:

1. Verifiers accept the new algorithm, while still accepting the old one.
2. Roots and intermediates, before the leaves they issue.
3. Signers and leaves switch.
4. Verifiers stop accepting the old algorithm, in a later PR, once everything signed with it has expired or been re-signed.

Update pinned keys and trust stores in the same PR as the certificate they pin, or in one that lands before it.

**Done when** every authentication plan item has a PR to ML-DSA, a PR to a stopgap with its open follow-up, or a blocker written in the report.

## 3. Close

Tell the user: the PRs opened, the items blocked and why, the stopgaps and what unblocks each, and the runbook steps that are theirs to do.
