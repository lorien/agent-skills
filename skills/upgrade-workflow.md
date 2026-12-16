# Upgrade Workflow: Remove ADR Tracking

This is a one-time upgrade instruction for an existing project that adopted an
older version of the workflow. Run it from the target project when asked to
follow `/web/agent-skills/skills/upgrade-workflow.md`. Do not copy this
document into the target project's resident workflow files.

## Goal

Remove the standalone architecture decision record (ADR) component from a
project that was created with the older workflow. The only purpose of the
specification is fast orientation for future agents. There are no stable
decision IDs to preserve: drop the numbered ADR directory, its status and
supersession rules, and its dedicated workflow file. Keep only still-relevant
guardrails as short settled-constraint notes in the topical docs, where they
stay current with the design.

## Rules

- Work only on the ADR removal. Do not sync unrelated drifted workflow files
  or rewrite unrelated documentation.
- Preserve live behavior and design truth. Move only constraints that an
  agent might plausibly reverse; drop history, statuses, dates, numbering,
  and superseded rationale.
- Never edit unrelated uncommitted work. Record the dirty-tree state before
  your first edit and keep your changes separable from it.
- Do not rewrite historical reports or archives. History stays in the
  preserved locations described below and in version control.
- Detect whether the repository uses git or Mercurial and use the matching
  commands.
- Present the migration proposal and get owner approval before making any
  edit.

## Scan Roots

Use the same roots for inspection, editing, and verification.

Preserved historical material, never edited:

- `spec/report/` (session reports and archived task records)
- `spec/run/` archives and run logs
- `deprecated/` directories
- version-control metadata directories

Live material, audit and update where ADR references or rules appear:

- `AGENTS.md`, `README.md`, and other repository-level docs
- every file in `spec/docs/`, including `overview.md`, `index.md`,
  `conventions.md`, `plan.md`, and all topical docs
- all active workflow and skill files, including `spec/skills/` and any
  other active location such as `.pi/skills/`, `.claude/` skills, or local
  variants such as `doc_sync.md`
- repository docs outside `spec/docs/`, component READMEs, and provenance
  files
- live source comments that point at ADR files
- project tooling and checks that encode ADR rules or validate ADR files

Search only tracked text files. Use VCS-aware search where possible (for
example `git grep` or `hg grep`), or exclude generated, vendored, ignored,
and binary paths such as `.venv`, `node_modules`, `var/`, `out/`, build
output directories, and VCS-ignored paths. Do not report matches from
generated or vendored trees.

Use case-insensitive patterns that catch bare ADR mentions and decision
records, not only filenames. For example:

```sh
grep -rniE '\badr(s|_tracking)?\b|decision[ -]record' <live-paths>
```

## Step 1: Inspect and Propose

1. Check the VCS type and record the pre-existing working-tree state.
2. List every file under `spec/docs/adr/` and the local ADR workflow file
   (for example `spec/skills/adr_tracking.md`).
3. Run the live scan above over all live material across the whole
   repository, excluding preserved historical paths and VCS metadata.
   Include hits in docs outside `spec/docs/`, active skill directories,
   provenance files, source comments, and checker/tooling files.
4. For each ADR, decide one disposition:
   - move one short constraint into a named topical doc and section, phrased
     as "Do not do X because Y", or
   - drop it.
   Keep only constraints an agent could plausibly reverse. Do not carry over
   dates, statuses, numbers, or a history narrative.
5. Check active plan records whose subject is ADR (for example "coordinate
   ADR numbers"): propose dropping them as obsolete or re-scoping them.
6. Check tooling and checks that read ADR files, validate ADR index/numbering
   status, or mention ADR in docstrings, messages, or output. List the
   required updates, including stale wording in checker messages.
7. Present a concise proposal to the owner:
   - the pre-existing dirty state,
   - the per-ADR move-or-drop mapping with target doc and section,
   - every file and line group to edit, rename, or delete,
   - dispositions for ADR-subject plan records,
   - ADR-aware tooling updates.
8. Wait for owner approval before editing.

## Step 2: Apply

1. Insert approved constraints into the target topical docs under a short
   heading that matches the doc's existing style, such as "Settled
   constraints". Keep each entry to one or two lines.
2. Install the replacement guidance into the migrated conventions and
   workflow files: settled constraints and rejected alternatives live in
   the affected topical doc and stay current with the design; task
   references name spec docs and reports; report amendments are spec/doc
   amendments. Do not merely delete ADR text without adding this guidance.
3. Delete `spec/docs/adr/` and the local ADR workflow file
   (`spec/skills/adr_tracking.md` or its equivalent).
4. Update active workflow and skill files that mention ADRs, including
   local variants such as `spec/skills/doc_sync.md` and project skill
   directories. Change only ADR-related lines and preserve all local
   customizations and unrelated workflow rules.
5. Update `AGENTS.md`, `spec/docs/overview.md`, `spec/docs/index.md`,
   `spec/docs/conventions.md`, `spec/docs/plan.md`, and other live docs:
   remove ADR workflow instructions, catalogs, reading-order steps, and
   dead `adr/` links or numbers. When editing a table-style index, keep the
   project's table format and column conventions intact.
6. Fix approved live references in READMEs, provenance files, and source
   comments by pointing at the relevant topical doc or removing the dead
   ADR reference.
7. Rename the local report workflow section from "Spec/ADR amendments" to
   "Spec amendments" and adjust its description.
8. Update ADR-aware tooling and checks so they do not expect deleted files
   and do not print stale ADR instructions or success messages.
9. Leave preserved historical material untouched.
10. Follow the target project's workflow for completing the task, including
    any required report and approval steps.

## Step 3: Verify

1. Re-run the live scan with the same patterns and the same exclusions.
   Only preserved historical directories may still contain ADR references.
2. Confirm `AGENTS.md` and `spec/docs/index.md` point only at existing
   files, and no live doc or workflow points at the removed ADR directory.
3. Run the project checks described in its testing or development doc.
   Confirm no check expects deleted ADR files or emits stale ADR
   instructions.
4. Review the diff for this task only: confirm it contains only intended
   ADR-removal changes and leaves pre-existing uncommitted work intact.
5. Commit according to the repository's conventions. Use path-scoped
   commits so unrelated modified files are not included. In Mercurial,
   prefer explicit paths (`hg commit <paths>`) over broad include patterns.
6. Report what moved, what was dropped, and the verification result.
