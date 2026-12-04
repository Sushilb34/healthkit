# Slice 029: a rule-shapes kit, so a fixed bug becomes a tested project rule

Status: **proposed** (2026-12-04), waiting for the owner. Not part of D-027's two phases:
it is the "miss-to-rule drafts" item on the not-yet list, asked for in `FEEDBACK.md`
section 1 (2026-12-04, idea). No code until approved.

## Why (`FEEDBACK.md` 1, QuickRPA)

1. While fixing bugs, the QuickRPA backend wrote 13 project rules in `.healthkit/rules/`.
   Each one started from nothing: the Opengrep syntax, the examples, and proving that the
   rule flags the bug and nothing else.
2. The proving mattered. 2 of the first 5 drafts were wrong before they were proved: one
   missed real bugs and raised false alarms, one raised false alarms and missed a plural.
3. Most of the 13 are the same few ideas with different names in them, so the work of
   writing and proving them can be shared without sharing any project's knowledge (D-022).

## Measured first (QuickRPA backend, Opengrep 2.1.0, healthkit 2a41a24, 2026-12-02..04)

- **Shapes:** 10 of the 13 rules fit one of 7 general shapes; 3 stayed project-only.

  | Shape | The rule says | Rules |
  |---|---|---|
  | filtered-read | reads of certain models carry a filter (skip deleted rows) | 1 |
  | required-argument | calls to certain functions pass one of certain arguments | 1 |
  | one-door | a field is written in one place only | 2 |
  | append-only | rows of certain models are never updated or deleted | 1 |
  | enqueue-on-commit | a background job starts after the transaction commits | 1 |
  | ids-only-data | a metadata sink (an audit dict, a status print) gets ids and labels only | 3 |
  | uncaught-call | a call that must never sit inside a catch-all `except` | 1 |

- **Templates:** filled with QuickRPA's names, all 8 (7 shapes, ids-only-data in a dict
  form and a print form) pass their examples, and the 6 that have a one-rule twin find
  exactly the same lines in today's code as the hand-written rules.
- **Proofs** reproduced the hand-measured numbers: run status 7 hits before its fixing
  commit and 2 after; permission scope 13 before, 0 after; planted leaks 3 of 3 caught.
- **Not measured on a second project yet** (D-022).
- **Layout:** healthkit's own rules pair `<id>.yaml` with `<id>.py` examples
  (`src/healthkit/rules/`). QuickRPA put its examples in `rules/tests/`. The kit follows
  healthkit's pairing; to check before building: that a project-rule run ignores `.py`
  files in `.healthkit/rules/`.

## Design

1. **A new top-level folder `kit/`, outside `src/`.** Not installed, never imported by
   healthkit: the core and its budget (D-028) do not change. A project copies what it
   needs, or runs the scripts from a clone.
2. **`kit/README.md`, the rule standard.** Every project rule carries `metadata` with
   `source` (the fixing commit or incident), `kind` (`pattern`, `structure` or
   `knowledge`: the miss-log kinds a rule can catch), `added` (a date) and `shape`, plus
   examples with `# ruleid:` and `# ok:` lines. A table of the shapes says when to use each.
3. **`kit/templates/<shape>.yaml` + `.py`:** one per shape, with placeholders such as
   `{{MODEL}}` and no name from any project.
4. **`kit/fill_template.py VALUES.toml OUT_DIR`:** fills a template from a values file
   (`tomllib`, standard library). It refuses a missing value and a value the template
   never uses.
5. **`kit/check_rules.py RULES_DIR`:** the standard as a check. Every rule has the
   metadata, at least one `ruleid` and one `ok` example, and `opengrep test` passes. Exit
   0, 1 or 2, as healthkit's. A project runs it as a `[[check]]`.
6. **Size:** about 205 non-blank lines of source (checker 129, fill 75); the templates
   are test data. Under D-016's 300.

## Out of scope

- The proof script (examples; the bug flagged before its fix and not after, or in planted
  copies of real files; today's hits listed for a person). About 210 lines: its own slice
  (030), its own spec.
- Fact finders for Django names: healthkit's Django pack already lists soft-delete models,
  so reuse its output first.
- Shapes as a built-in `config.toml` setting; any change to how project rules run; any
  QuickRPA rule or name.

## Decisions for the owner (stop-and-ask list)

- **A dependency:** the checker reads rule YAML with PyYAML 6.0.2, pinned and for the kit
  only (`uv run --with pyyaml==6.0.2`); healthkit itself still has none.
- **A new folder outside `src/`:** a layout decision, so a D- entry if approved.
- **One project so far:** ships marked "measured on one project" unless a second project
  is measured first. Candidate: mulearnbackend, already used in D-023.

## Failure modes, each with a test

- a rule with no examples, or only `ruleid` ones, or only `ok` ones: the checker fails
  and names the rule (measured: `opengrep test` exits 0 for all three, as it does for
  the fixture with no rule that slice 011 found);
- metadata missing a field, or a `shape` that is not kebab-case: fails, names the field;
- `opengrep test` given a relative rules path ("the config must be a local directory"):
  the checker always passes absolute paths;
- paths with spaces (Windows user folders);
- Opengrep missing, or `HEALTHKIT_OPENGREP` pointing nowhere: exit 2, never a pass;
- unreadable YAML: exit 2 with the file name; a BOM or CRLF reads like plain UTF-8;
- a value missing, or an unused value given: refused and named; an output rule that
  already exists: refused unless `--force`.

## Acceptance

Tests failing first (`tests/kit/`); mutants (remove every `ok` example: the checker
fails); full suite; live on a QuickRPA clone: the 8 templates filled with its names pass
the checker, and the 6 with a one-rule twin find the same lines as its hand-written rules;
`src/` line count unchanged; a fresh-agent check, its cases re-run by hand where it pastes
no output.
