---
name: pi-norm-spec
description: Use when pi needs to inspect, author, validate, or diagnose project .norm conventions and their automatic path-scoped context.
---

# pi-norm-spec

Use this Skill for the pi-specific workflow around canonical `.norm`
conventions. `norm-spec` remains the format, collection, and validation
authority; this adapter does not implement an alternative parser or validator.

## Runtime behavior

- Before each provider request, pi-norm-spec recollects conventions for
  up to four recently observed targets through the verified bundled Rust
  runtime. Scopes appear most recent first, with conventions ordered most
  specific first within each scope and shared declarations included once.
- The convention message is ephemeral. Empty or failed collection removes
  the previous message from the next request. Inspect `/norm-status` for
  an empty result or the cause of a failure.
- The layout index precedes the convention sections when rules are
  available. Pi refreshes the layout snapshot at session start and after
  a supported edit or write to a `.norm` file.
- Built-in read, edit, and write track the file's parent for the next
  provider request. Built-in grep, find, and ls track their observed
  path. Shell and custom-tool paths require explicit collection.
- A successful built-in write or edit triggers strict whole-project `.norm`
  validation. Green results update status without adding history; findings or
  validation failures are appended to that completed tool result as bounded
  soft feedback. Shell commands, custom tools, and failed edits do not trigger
  this path.
- Natural-language conventions are prompt guidance. Do not claim that a rule
  was mechanically enforced unless pi-norm-spec reports a typed enforcement
  decision.

Post-edit feedback means the mutation already happened. It does not block,
roll back, prove project-file compliance, or satisfy the hard-enforcement
prerequisites.

Run `/norm-status` to inspect runtime identity, active targets, the number
of collected conventions, or a visible failure.

## Before modifying a target

When rules need to be visible before the first modification, run the
bundled `norm collect --root . --target <path>` and read the applicable
referenced documents before issuing the write. For a new file, collect
its existing parent directory. Automatic tracking can supply the next
request after a supported tool observes a path. A read in the same tool
batch as a write leaves no intervening model request for the new rules.

## Cold start

No `.norm` files is a valid project state. The adapter shows one notice and
does not create or modify files. Ask the user before initializing conventions.

When the user chooses to add conventions, select a canonical profile and use
the bundled `norm` CLI's explicit `init`, `collect`, and `validate` workflows.
Do not substitute an arbitrary executable found on `PATH`. The installed
platform package's documented CLI path is the runtime source of truth.

## Canonical authoring and diagnosis

Consult the exact upstream release documentation rather than reproducing its
schema or profile rules here:

- [Format specification](https://github.com/CyanoOrg/norm-spec/blob/v0.1.0-rc.1/docs/SPEC.md)
- [Profile guide](https://github.com/CyanoOrg/norm-spec/blob/v0.1.0-rc.1/docs/PROFILE-GUIDE.md)
- [Installation and upgrade](https://github.com/CyanoOrg/norm-spec/blob/v0.1.0-rc.1/docs/INSTALLATION.md)

For diagnosis:

1. Run `/norm-status`; runtime or identity failures are not an empty project.
2. Collect for the exact file or directory being operated on and preserve the
   returned most-specific-first order.
3. Run strict validation after authoring or editing conventions.
4. Report stable machine codes and paths. Never replace an error with an empty
   ruleset, a hand-written YAML parse, or a successful skip.
