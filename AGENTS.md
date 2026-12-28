# Engineering rules
Home Assistant is the canonical controller; Apple Home remains a supported everyday interface. Prefer native/local integrations. No essential operation may depend on AI or a custom dashboard.
1. Read live configuration, actual entity IDs, dependencies and current hashes before proposing a change.
2. Record exact diff, impact, acceptance criteria, backup and rollback; obtain owner approval before persistent HA changes. Separate approval for security, access, EV actuation and safety-sensitive changes. Never autonomously unlock, expose services or disable protections.
3. Use synthetic fixtures in Lab; no actuator bindings until explicitly approved. Unknown, stale and unavailable are distinct; never infer secure from missing data.
4. Use small reviewable changes, test locally, verify on Apple devices and HA Green, read back changed objects, record results and stop on mismatch.
5. Keep native fallback and prior releases. Never delete existing entities or configuration without separate permission. Do not publish secrets or home identifiers.
6. Release gates: G0 recovery before live writes; F1/F2 foundation; P2.1 Lab only; C1 read mirror; C2 contextual/validated data; C3 allowlisted controls and overrides; E1 energy; H1 diagnostics; L1 advisory learning; R1 seven-day parallel trial and approval; L2 bounded adaptation separately approved.

## Public-source boundary
Assume all GitHub content is public. Publish reusable software and synthetic examples only. Keep instance bindings, live fingerprints, household maintenance evidence, schedules and private deployment manifests outside GitHub. Do not include private details in issues, PRs, CI logs or artifacts. Public CI must never connect to the live home. Review privacy before publishing; see SECURITY.md. Repository visibility does not relax recovery or owner approval gates.

## Mission Control handovers

Codex, Claude Code and Antigravity follow this file. Start at the repository
root. These instructions do not synchronise sessions or grant permissions.

1. **Start or resume.** Read the task, latest handover and relevant decisions.
   Check the branch, base, HEAD, working tree and overlapping issues or PRs.
   Verify inherited claims against current evidence. Repeat affected checks
   after drift. If ownership conflicts, leave the disputed files untouched.
2. **Work.** Identify the writer by tool and session, with one writer per
   overlapping change. Keep review read-only unless ownership transfers.
   Preserve unrelated edits. Record failed and skipped checks as well as passes.
3. **Hand over.** Use the fields below in the existing task record when
   authorised, otherwise return them to the requester. Keep one current
   checkpoint. Never infer approval from a claim, passing test or deployment.

- **Scope** — task, tool/session, branch, base and candidate revision, paths
  changed and any uncommitted work.
- **Outcome** — what changed, what was only reported and what remains open.
- **Evidence** — date, environment, checks, results and safe references.
  Separate implementation, testing, deployment, real-world verification and
  owner acceptance. Mark missing evidence as unknown or untested.
- **Next** — blocker, decision or approval needed, one concrete next step
  and who holds or receives the work. A proposed recipient must confirm
  ownership before editing.

Check [privacy rules](SECURITY.md), the [roadmap](docs/roadmap.md) and
[decisions](docs/decisions.md) first. Confirm the writer and file scope
with the requester or in the authorised task thread before editing.
Keep live evidence in owner-controlled private storage. Public handovers
may describe only reusable changes and synthetic results. Omit private
paths, identifiers, fingerprints, household activity and live evidence links.
A Lab pass leaves physical-device acceptance and live approval outstanding.
