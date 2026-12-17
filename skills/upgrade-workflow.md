# Upgrade Workflow

This is a one-time upgrade instruction for an existing project that adopted an
older version of the workflow. Run it from the target project when asked to
follow this upgrade workflow. Do not copy this document into the target
project's resident workflow files.

## Goal

Bring an existing project's installed workflow files in line with the current
canonical workflow templates. The canonical resident templates are the sibling
workflow files in the directory that contains this prompt file (currently
`work.md`, `task_tracking.md`, and `report_tracking.md`), not the target
project's working directory. If this prompt was fetched from a URL, resolve its
companions from the same URL directory. The installed copies live in the target
project's `spec/skills/` (or its equivalent) and may include local variants or
extra workflow files carrying copied canonical sections.

Merge new and changed instructions into the project's workflow files, remove
obsolete instructions, and preserve project-specific customizations. The
Current Upgrade section below describes the specific change this run must also
apply.

## Rules

- Work only on workflow upgrade changes. Do not rewrite unrelated
  documentation or code, and respect any scope limit stated in the Current
  Upgrade section.
- Never edit unrelated uncommitted work. Record the dirty-tree state before
  your first edit and keep your changes separable from it.
- Preserve local customizations: VCS-specific wording (git, hg, Mercurial),
  local variants, extra workflow files, and project-specific additions. Merge
  instructions; never overwrite local files wholesale.
- Do not rewrite historical reports or archives. History stays in preserved
  locations and in version control.
- Detect whether the repository uses git or Mercurial and use the matching
  commands.
- Present the upgrade proposal and get owner approval before making any edit.

## Step 1: Inspect and Propose

1. Check the VCS type and record the pre-existing working-tree state, including
   modified and untracked files that must not be touched.
2. Read the canonical sibling templates from the directory containing this
   prompt file. Read the target project's installed workflow files under
   `spec/skills/` plus local variants and extra files that carry copied
   workflow sections.
3. Compare semantically and identify:
   - new canonical workflow files to install into the target's `spec/skills/`
     or equivalent;
   - instructions or rules to add;
   - changed instructions to merge into existing wording;
   - obsolete instructions to remove;
   - local customizations to preserve, including VCS commands, local wording,
     extra workflow files, and project rules;
   - conflicts where local wording differs and owner judgment is needed.
   Also note any live reference in `AGENTS.md`, docs, indexes, conventions, or
   tooling affected by a renamed or removed workflow file.
4. Read the Current Upgrade section below and determine whether it applies to
   this project. Skip it when the project already has that upgrade. When it
   applies, include its dispositions, cleanup, and verification in the
   proposal.
5. Present an approval-gated proposal to the owner:
   - the pre-existing dirty state;
   - a per-file merge map with exact additions, replacements, deletions,
     target sections, and local customizations to keep;
   - newly installed canonical files;
   - conflicts needing owner judgment;
   - affected live references and tooling;
   - all items required by the applicable Current Upgrade section.
6. Wait for owner approval before editing.

## Step 2: Apply

1. Install approved new canonical workflow files into the target's
   `spec/skills/` or equivalent. If the project already has a local variant
   for that workflow concern, merge into the variant instead of adding a
   duplicate file.
2. Merge approved additions, replacements, and deletions into the installed
   workflow files. Preserve local customizations and any rules the target
   project added.
3. Apply the approved steps of the applicable Current Upgrade section,
   preserving local customizations and unrelated workflow rules.
4. Update live references affected by renamed or removed workflow files, along
   with owner-approved doc or tooling updates. Keep the project's existing
   list and table formatting conventions intact. Leave preserved historical
   material untouched.
5. Follow the target project's workflow for completing the task, including
   any required report and approval steps. Commit with path-scoped paths so
   unrelated modified files are not included. In Mercurial, prefer explicit
   paths (`hg commit <paths>`) over broad include patterns.

## Step 3: Verify

1. Confirm the merge: obsolete canonical instructions are gone, new canonical
   files are installed, and local customizations remain intact.
2. Complete the verification required by the applicable Current Upgrade
   section.
3. Confirm live docs and workflow files point only at existing files and no
   stale instructions remain for renamed or removed workflow files.
4. Run the project checks described in its testing or development doc.
   Confirm no check expects removed files or emits stale instructions.
5. Review the diff for this task only: confirm it contains only intended
   workflow-upgrade changes and leaves pre-existing uncommitted work intact.
6. Commit according to the repository's conventions when the commit step is
   part of the approved plan.
7. Report what changed per file, which local customizations were preserved,
   how conflicts were resolved, the applicable upgrade dispositions, and the
   verification result.

## Current Upgrade: Remove ADR Tracking

Applies only to projects that still have the ADR component installed (usually
`spec/docs/adr/` or a local `adr_tracking.md`). Skip this entire section if
ADRs are already gone. If the project's workflow files already follow the
rules in this section, do not merge older wording from the canonical
templates that these rules forbid. When it applies, the generic protocol is
limited to the approved ADR-removal changes plus live references they
invalidate: work only on ADR removal; do not sync unrelated drifted workflow
files or rewrite unrelated documentation.

### ADR Dispositions

Remove the standalone architecture decision record component. The only purpose
of the specification is fast orientation for future agents. There are no stable
decision IDs to preserve: drop the numbered ADR directory, its status and
supersession rules, and its dedicated workflow file.

The topical docs already carry the current design. Dropping is the default
disposition for every ADR. Moving one line is the exception: move only a single
short current constraint that is missing from the topical docs and that an
agent could plausibly reverse. Never copy an ADR's Context, decision recap,
Consequences, status, dates, numbering, prose rationale, or a
rejected-alternatives list.

For each ADR, choose one disposition:

- `drop`;
- `drop (already covered by <file and section>)`;
- `move one line` into a named topical doc and section.

Before proposing any move, read the target doc section and search it for the
rule. Move only when the directive is absent from current docs, could plausibly
be reversed by an agent, and can be stated as one short present-tense line (for
example "Do not do X because Y"). Most ADRs should be dropped. A concrete trap
may become one present-tense constraint line at most; otherwise drop it. Do not
add a constraint that the target doc already states.

### Scan Roots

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
- all active workflow and skill files, including `spec/skills/` and any other
  active location such as `.pi/skills/`, `.claude/` skills, or local variants
  such as `doc_sync.md`
- repository docs outside `spec/docs/`, component READMEs, and provenance
  files
- live source comments that point at ADR files
- project tooling and checks that encode ADR rules or validate ADR files

Search only tracked text files. Use VCS-aware search where possible (for
example `git grep` or `hg grep`), or exclude generated, vendored, ignored, and
binary paths such as `.venv`, `node_modules`, `var/`, `out/`, build output
directories, and VCS-ignored paths. Do not report matches from generated or
vendored trees.

Use case-insensitive patterns that catch bare ADR mentions and decision
records, not only filenames. For example:

```sh
grep -rniE '\badr(s|_tracking)?\b|decision[ -]record' <live-paths>
```

### Inspect and Propose

In addition to the generic Step 1 inspection:

1. List every file under `spec/docs/adr/` and the local ADR workflow file (for
   example `spec/skills/adr_tracking.md`).
2. Run the live scan over all live material across the repository, excluding
   preserved historical paths and VCS metadata. Include hits in docs outside
   `spec/docs/`, active skill directories, provenance files, source comments,
   and checker/tooling files.
3. Check active plan records whose subject is ADR (for example "coordinate ADR
   numbers"): propose dropping them as obsolete or re-scoping them.
4. Check tooling and checks that read ADR files, validate ADR index/numbering
   status, or mention ADR in docstrings, messages, or output. List the required
   updates, including stale wording in checker messages.
5. In the proposal, include:
   - the per-ADR disposition; for every `move one line`, show the exact line to
     add, the target doc and section, and one sentence naming the realistic
     mistake an agent would otherwise make. If that mistake cannot be named,
     choose `drop`;
   - the exact one-sentence replacement guidance and its single target doc and
     section;
   - every file and line group to edit, rename, or delete;
   - dispositions for ADR-subject plan records;
   - ADR-aware tooling updates.

### Apply

In addition to the generic Step 2 apply steps:

1. Insert approved move lines into the most relevant existing section of the
   target topical doc. Do not create a "Settled constraints" heading or block
   by default; create a new heading only when the doc has no suitable section
   and at least one line is approved. Keep each entry to one short sentence.
2. Install the replacement guidance as one short positive sentence in the
   single document that defined the old ADR/documentation convention. Choose
   the location in this order:
   - the document and section that previously stated the ADR convention, when
     it is a conventions or documentation-rules document;
   - the `Documentation` section of `conventions.md`;
   - an existing doc that describes the documentation workflow (for example
     `overview.md` or docs guidance in `AGENTS.md`);
   - otherwise the most relevant existing topical doc.
   Never create a new file for it. Use wording such as "Non-obvious settled
   constraints are recorded as current rules in the affected topical
   document." Do not append prohibitions or references to removed ADR files,
   and do not duplicate the sentence in any other doc or workflow file. This
   replacement guidance is not a reason to copy any specific ADR's content.
3. Delete `spec/docs/adr/` and the local ADR workflow file
   (`spec/skills/adr_tracking.md` or its equivalent).
4. Update active workflow and skill files that mention ADRs, including local
   variants such as `spec/skills/doc_sync.md` and project skill directories.
   Change only ADR-related lines and preserve all local customizations and
   unrelated workflow rules. Change task-tracking `References:` guidance to
   name spec docs and reports. Remove duplicate guidance that describes
   rejected alternatives or a separate decision-history file.
5. Update `AGENTS.md`, `spec/docs/overview.md`, `spec/docs/index.md`,
   `spec/docs/conventions.md`, `spec/docs/plan.md`, and other live docs:
   remove ADR workflow instructions, catalogs, reading-order steps, and dead
   `adr/` links or numbers. When editing a table-style index, keep the
   project's table format and column conventions intact.
6. Fix approved live references in READMEs, provenance files, and source
   comments by pointing at the relevant topical doc or removing the dead ADR
   reference.
7. Rename the local report workflow section from "Spec/ADR amendments" to
   "Spec amendments" and adjust its description.
8. Update ADR-aware tooling and checks so they do not expect deleted files and
   do not print stale ADR instructions or success messages.

### ADR Verification

In addition to the generic Step 3 verification:

1. Re-run the live scan with the same patterns and the same exclusions. Only
   preserved historical directories may still contain ADR references.
2. Confirm `AGENTS.md` and `spec/docs/index.md` point only at existing files,
   and no live doc or workflow points at the removed ADR directory.
3. Confirm no project check expects deleted ADR files or emits stale ADR
   instructions.
4. Review the diff for duplicate preservation and history: confirm the
   replacement guidance appears once in the canonical doc selected above, is a
   positive current rule with no appended prohibitions or references to
   removed files, is not duplicated in any other doc or workflow file, no
   moved line restates a rule already present in the target doc, no ADR
   history, decision recap, rejected-alternatives list, or prose rationale was
   copied, no negative meta-rule about logs or history files remains in edited
   docs or workflow files, and every moved line is a current directive that
   was absent before.
5. Report what moved, what was dropped, and the reason each kept item was not
   already covered, plus the verification result.
