# Project Context

`project/` is this repository's context system. Its subfolders are meant to be read together.

## Authority Order

1. `canon/` - ratified source of truth for what must be true.
2. `decisions/` - accepted decisions about how to satisfy canon.
3. `guides/` - explanatory documentation.
4. `notes/` - informal or archived context.
5. Code - authoritative for what currently runs, but not for what the system is supposed to do when it conflicts with ratified canon or accepted decisions.

If these sources conflict, ratified canon wins unless the human explicitly says otherwise.

## Working Rule

Before changing behavior, read the relevant canon first. If canon is missing, ambiguous, or internally inconsistent, flag the gap before implementing new behavior.
