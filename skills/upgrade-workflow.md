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
supersession rules, and its dedicated workflow file.

The topical docs already carry the current design. Dropping is the default
disposition for every ADR. Moving one line is the exception: move only a
single short current constraint that is missing from the topical docs and
that an agent could plausibly reverse. Never copy an ADR's Context, decision
recap, Consequences, status, dates, numbering, prose rationale, or a
rejected-alternatives list. Installed replacement guidance is one short
positive sentence stating a current rule; do not add negative meta-rules
about separate logs or history files.

## Rules

- Work only on the ADR removal. Do not sync unrelated drifted workflow files
  or rewrite unrelated documentation.
- Preserve live behavior and design truth. Drop history, statuses, dates,
  numbering, rationale essays, and superseded alternatives by default.
- Do not copy an ADR's Decision section, rejected-alternatives list, or
  prose rationale into a topical doc. A concrete trap may become one
  present-tense constraint line at most ("Do not do X because Y"); otherwise
  drop it.
- Write replacement guidance as one short positive sentence. Do not add
  negative meta-rules about separate logs or history files, and do not
  append extra prohibitions to the sentence.
- Do not add a constraint that the target doc already states. If the rule is
  already covered, the disposition is `drop (already covered)`.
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
   - `drop`,
   - `drop (already covered by <file and section>)`, or
   - `move one line` into a named topical doc and section.
   Before proposing any move, read the target doc section and search it for
   the rule. Move only when the directive is absent from current docs, could
   plausibly be reversed by an agent, and can be stated as one short
   present-tense line (for example "Do not do X because Y"). Most ADRs
   should be dropped. Do not carry over dates, statuses, numbers, decision
   recaps, consequences, or a rejected-alternatives list.
5. Check active plan records whose subject is ADR (for example "coordinate
   ADR numbers"): propose dropping them as obsolete or re-scoping them.
6. Check tooling and checks that read ADR files, validate ADR index/numbering
   status, or mention ADR in docstrings, messages, or output. List the
   required updates, including stale wording in checker messages.
7. Present a concise proposal to the owner:
   - the pre-existing dirty state,
   - the per-ADR disposition; for every `move one line`, show the exact
     line to add, the target doc and section, and one sentence naming the
     realistic mistake an agent would otherwise make. If that mistake cannot
     be named, choose `drop`,
   - the exact one-sentence replacement guidance and its single target doc
     and section,
   - every file and line group to edit, rename, or delete,
   - dispositions for ADR-subject plan records,
   - ADR-aware tooling updates.
8. Wait for owner approval before editing.

## Step 2: Apply

1. Insert approved lines into the most relevant existing section of the
   target topical doc. Do not create a "Settled constraints" heading or
   block by default; create a new heading only when the doc has no suitable
   section and at least one line is approved. Keep each entry to one short
   sentence.
2. Install the replacement guidance as one short positive sentence in the
   single document that defined the old ADR/documentation convention.
   Choose the location in this order:
   - the document and section that previously stated the ADR convention,
     when it is a conventions or documentation-rules document;
   - the `Documentation` section of `conventions.md`;
   - an existing doc that describes the documentation workflow (for
     example `overview.md` or docs guidance in `AGENTS.md`);
   - otherwise the most relevant existing topical doc.
   Never create a new file for it. Use wording such as "Non-obvious settled
   constraints are recorded as current rules in the affected topical
   document." Do not append prohibitions or references to removed ADR
   files, and do not duplicate the sentence in any other doc or workflow
   file. This replacement guidance is not a reason to copy any specific
   ADR's content.
3. Delete `spec/docs/adr/` and the local ADR workflow file
   (`spec/skills/adr_tracking.md` or its equivalent).
4. Update active workflow and skill files that mention ADRs, including
   local variants such as `spec/skills/doc_sync.md` and project skill
   directories. Change only ADR-related lines and preserve all local
   customizations and unrelated workflow rules. Change task-tracking
   `References:` guidance to name spec docs and reports. Also remove or
   replace any existing duplicate generic guidance in these files that uses
   rejected-alternatives or history wording, even when it does not contain
   the token ADR and was not found by the ADR scan.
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
4. Review the diff for duplicate preservation and history: confirm the
   replacement guidance appears once, in the canonical doc selected above,
   is a positive current rule with no appended prohibitions or references
   to removed files, is not duplicated in any other doc or workflow file,
   no moved line restates a rule already present in the target doc, no ADR
   history, decision recap, rejected-alternatives list, or prose rationale
   was copied, no negative meta-rule about logs or history files remains in
   edited docs or workflow files, and every moved line is a current
   directive that was absent before.
5. Review the diff for this task only: confirm it contains only intended
   ADR-removal changes and leaves pre-existing uncommitted work intact.
6. Commit according to the repository's conventions. Use path-scoped
   commits so unrelated modified files are not included. In Mercurial,
   prefer explicit paths (`hg commit <paths>`) over broad include patterns.
7. Report what moved, what was dropped, and the reason each kept item was
   not already covered, plus the verification result.
