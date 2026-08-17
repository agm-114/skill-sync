---
name: ast-grep
description: Use ast-grep (`sg`/`ast-grep`) for structural code search, AST-aware refactors, safe code rewrites, custom lint rules, and large-scale migrations. Trigger when the target syntax shape is known and plain text search is too brittle, or when the user asks to find, replace, verify, or codemod code structurally across tree-sitter-backed languages. Prefer file/text search for cold repository discovery, cross-file relationships, and configuration references before narrowing with ast-grep.
---

# ast-grep

Created by Codex.

## Quick Start

Use `rg` first to discover filenames, vocabulary, configuration references, and representative code. Use ast-grep after the target syntax shape is known. Read the matched code afterward when runtime behavior, lifecycle, or cross-file relationships matter.

Check availability:

```bash
sg --help
ast-grep --help
```

If neither command exists, explain that ast-grep is not installed and install it globally with pnpm:

```bash
pnpm add --global @ast-grep/cli
```

## One-off Search

Use `sg run` or the top-level CLI form, depending on the installed version. Always pass a language when the extension is ambiguous.

```bash
sg run --pattern 'console.log($$$ARGS)' --lang ts
ast-grep --pattern 'console.log($$$ARGS)' --lang ts
```

Common flags:

- `--pattern` / `-p`: syntax-shaped pattern to match.
- `--lang` / `-l`: language such as `ts`, `tsx`, `js`, `py`, `rs`, `go`, `java`, `c`, `cpp`, `css`, `html`, or `yaml`.
- `--rewrite` / `-r`: replacement pattern.
- `--interactive` / `-i`: review replacements interactively.
- `--files-with-matches`: return only matching paths.
- `--json=compact`: return stable machine-readable matches for counting or automation.
- `--inspect summary`: report which files were scanned or skipped.
- `--globs`: include or exclude paths explicitly.

Pattern metavariables use `$NAME` for a single AST node and `$$$NAME` for a variadic capture. Use uppercase names for captures.

## Prevent False Negatives

Do not treat zero matches as proof of absence until both file coverage and query parsing have been checked.

Audit ignored or hidden inputs when generated code, caches, vendored sources, or decompiled files are in scope:

```bash
sg run -p '$SENSOR.SetTargetedObject($TARGET)' -l csharp --inspect summary path
sg run -p '$SENSOR.SetTargetedObject($TARGET)' -l csharp --no-ignore hidden --no-ignore vcs path
```

Only lift ignore rules for paths the user placed in scope.

Inspect how a pattern parses when an obvious match is missing:

```bash
sg run -p 'private SomeType[] $FIELD;' -l csharp --debug-query=ast path
```

A snippet can parse as the wrong construct. For example, a bare C# field declaration parses as a local declaration. Embed it in the smallest valid context and select the intended node:

```bash
sg run -l csharp \
  -p 'class C { [SerializeField] private SomeType[] µFIELD; }' \
  --selector field_declaration path
```

Use `µNAME` when a grammar rejects `$NAME` in an identifier position. Include required attributes or modifiers in a one-off contextual pattern; use a YAML rule with relational constraints when those details should vary. Read `references/rules.md` for that workflow.

Prefer `--json=compact` or `--files-with-matches` over parsing human-formatted terminal output.

## Rewrites

For code-changing tasks, start with a read-only search, then run an interactive rewrite or inspect the diff before saving.

```bash
sg run -p '$A && $A()' -r '$A?.()' -l ts
sg run -p 'console.log($$$ARGS)' -r 'logger.debug($$$ARGS)' -l ts -i
```

After applying changes, run the repo's normal formatter and tests. Treat ast-grep as the structural editing tool, not as proof that the resulting code is semantically correct.

## Project Rules

For repeated checks, codemods, or lint-style rules, create or update `sgconfig.yml` and rule YAML files instead of embedding long commands in shell history.

Use config-driven scans when:

- The rule needs constraints beyond a simple pattern.
- The user wants a reusable lint or migration.
- Multiple rules should run together.
- The result should be reviewed in CI or by future Codex runs.

Read `references/rules.md` before creating a non-trivial rule.

## Workflow

1. Discover candidate files and terminology with `rg` or the repository's file-search tools.
2. Read representative positive and negative examples and identify the language and exact syntax shape.
3. Draft the smallest read-only pattern and constrain its paths.
4. Audit file coverage with `--inspect summary`; audit the query with `--debug-query=ast` when matches are missing.
5. Inspect matches and nearby code. Use a contextual pattern, selector, or YAML rule when a simple snippet is ambiguous.
6. For automation, collect stable results with `--json=compact` or `--files-with-matches`.
7. For rewrites, apply interactively or inspect the diff before finalizing.
8. Run the repository's formatter and relevant tests or type checks.

## Evidence Limits

Ast-grep proves that syntax shapes exist; it does not prove runtime semantics. It does not automatically follow call graphs, serialized references, or relationships across code and configuration files. Use text search and targeted reads for those evidence chains. YAML matching is useful when YAML node structure matters, but plain search is often better for opaque IDs, prefab paths, and cross-file references.

## Safety

Avoid broad rewrites from the repository root until the pattern has been tested on representative files. Use path filters or run from a narrower directory when possible. Never assume textual similarity implies structural equivalence; validate with actual matches.
