# Agent Instructions

This is a Blood package (`package.blood` + `.blood` files) implementing a multi-provider AI SDK over Blood's `pkg/http` and `std.json`.

## Workflow & Checks

- Run `blood guide` for syntax/laws, `blood guide std` for typed stdlib signatures, and `blood guide list` for all topics.
- Run `blood check`, `blood test`, and `bandage --fail-on warn` after edits (both `blood` commands auto-sync disk; do not add `bandage-ignore-next-line` without a concrete reason).
- Keep tests offline using `http.Client.Stub` so no test requires network access.

## Language Convention

- All code, identifiers, filenames, comments, and documentation must be in **English**.

## Where Docs Live

- `README.md` = setup, providers, features, and usage (only existing doc page)

Use the repo's exact filename and only pages that exist. Update the page that already owns the fact; create a new page only when no existing page can own it.
