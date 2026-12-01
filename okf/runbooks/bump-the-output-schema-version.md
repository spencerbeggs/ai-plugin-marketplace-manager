---
type: Runbook
title: Bump the output schema version
description: Respond to a contract change in a published JSON Schema label by bumping OUTPUT_SCHEMA_VERSION, keeping the old label frozen in OUTPUT_SCHEMA_VERSIONS, regenerating with effected schema, and updating the prose Leg 3 pins.
resource: ../../src/schema/input.ts
status: stable
tags:
  - release
  - compat
sources:
  - id: input-schema
    resource: ../../src/schema/input.ts
    title: "OUTPUT_SCHEMA_VERSION and OUTPUT_SCHEMA_VERSIONS"
  - id: schemastore-config
    resource: ../../lib/scripts/schemastore.config.ts
    title: "the drift rules per entry"
  - id: schemastore-readme
    resource: npm:@effected/schemastore
    title: "drift policy, frozen labels, and exit codes"
generated:
  by: okfit/claude-code
  at: 2026-12-01T22:32:50Z
x-okfit-integrity:
  generated:
    body: 49b0a6dfe4bfc118
---

# Bump the output schema version

## Trigger

Either of:

- `pnpm schema:build` (or `pnpm schema:check`) exits `1` reporting **drift**
  on `output` or `input` — the entry has no `drift` key in
  `lib/scripts/schemastore.config.ts`[^schemastore-config], so it is held to
  the default `"semantic"` rules, and the regenerated document's contract
  differs from the committed one. The error line names the `$id`, the change
  class, the current label, and the suggested next label; each schema's
  status line shows the rules it was held to (`[rules semantic]`).[^schemastore-readme]
- You have made a contract-shaped change to `ReportOutput`
  (`src/schema/report-output.ts`) or `JsonInput` (`src/schema/input.ts`) —
  adding, removing, or retyping a field, changing an enum's members, or
  anything else `@effected/schemastore`'s `DocumentDiff` classifies as
  `"contract"` rather than `"annotations"` — at a label consumers already
  depend on.

For a label no payload has been emitted against, no bump is needed:
`drift: "open"` lets `pnpm schema:build` rewrite the document in place at
the same label. That is the state today: the `2.0` documents have not been
published yet, so both config entries carry `drift: "open"`
(`lib/scripts/schemastore.config.ts:67`, `72`; the check prints
`[rules open]`) and `1.0` is the frozen v1 label. This runbook is for the
moment a label has been published and the `drift` key deleted from its
entries, so they fall back to the default `"semantic"` rules: annotations
write, a contract change needs a bump.

## Steps

1. Run `pnpm schema:check`. It runs the identical walk with no writes and
   reports, per schema, unchanged, would-write, or drift, and exits `1` when
   a build would write or refuse anything — the same information the
   enforcing run acts on, surfaced safely first.
2. If a document reports drift, bump the label to the one the error
   suggested, or higher: the suggestion is a minor bump, and `DocumentDiff`
   cannot tell an additive change from a breaking one, so bump major by
   hand when you know it is breaking. Both edits are in
   `src/schema/input.ts`[^input-schema]:
   - `OUTPUT_SCHEMA_VERSION` (`src/schema/input.ts:8`) — a `major.minor`
     label. Both identities are built from it, so `SCHEMA_URL`,
     `INPUT_SCHEMA_URL`, and both config entries' current label move with
     it.
   - `OUTPUT_SCHEMA_VERSIONS` (`src/schema/input.ts:23`) — keep the old label
     in the array alongside the new one. The old label becomes a **frozen**
     version whose file the CLI verifies still exists and still declares
     exactly its derived `$id`, but never regenerates; advertising a label
     with nothing on disk, or with a file whose `$id` is absent or
     different, fails the pre-flight before anything is written. A change to
     the hosting (`repo`, `branch`, or `path` in `HostedSchema.github`)
     therefore moves every frozen label's `$id` and is a re-publish event
     for all of them.
   Leave the entries without a `drift` key — a new label has no predecessor
   on disk, so its first write is `created`, never drift. Restore
   `drift: "open"` only if the new label should iterate in place before it
   ships.
3. Run `pnpm schema:build`. The new label writes
   `schemas/<version>/output.json` and `schemas/<version>/input.json`; the
   previous label's files under `schemas/<old-version>/` are untouched.
4. Update the prose that spells the URL and paths by hand: `action.yml`'s
   `result` description (`action.yml:78-81`) and the README's example
   `$schema` and the two `schemas/<version>/…` document links
   (`README.md:174`, `142`, `160`). Leg 3 of
   `__test__/action-contract.test.ts` fails until they match `SCHEMA_URL`,
   `INPUT_SCHEMA_URL`, and each identity's `fileName`
   (`__test__/action-contract.test.ts:142-170`).
5. Run `pnpm schema:check` again and `pnpm test`. The check fails on a stale
   or missing document, on a frozen file whose `$id` is absent or differs
   from the derived one, and on any gate failure; the test pins the prose.
6. Add a changeset describing the schema version bump — the emitted
   `$schema` value changes, which consumers see.

**The one-run overrides** rewrite a published document in place at the
**same** label instead of writing a new one: `pnpm schema:build --drift=open`
holds every schema to the `"open"` rules for that run (`--force` is its
shorthand), and `--allow=contract` or `--allow=annotations` (repeatable)
writes every change of that kind whatever the rules say. Skip them unless
you are repairing a document whose committed text no longer parses. Using
either against a label consumers already depend on breaks every consumer
pinned to that version's `$schema` URL.

## End state

`pnpm schema:check` reports every schema unchanged and exits `0`, `pnpm test`
is green, and the repository has a new `schemas/<version>/` pair committed
alongside the previous label's files, which are unchanged and now listed as
a frozen label in `OUTPUT_SCHEMA_VERSIONS`. The changeset for the bump is in
place.

See also: [versioned-schema-documents](../decisions/versioned-schema-documents.md),
[effect-schemas](../models/effect-schemas.md),
[result-output](../interfaces/result-output.md).

[^input-schema]: `../../src/schema/input.ts`
[^schemastore-config]: `../../lib/scripts/schemastore.config.ts`
[^schemastore-readme]: `npm:@effected/schemastore`
