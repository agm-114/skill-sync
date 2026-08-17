# ast-grep Rule Reference

Use YAML rules for reusable scans and codemods. Keep simple one-off searches in CLI commands; move to YAML when a rule needs constraints, relational matching, fix text, severity, or repeat use.

## Minimal Rule

```yaml
id: no-console-log
language: TypeScript
rule:
  pattern: console.log($$$ARGS)
message: Avoid console.log in committed TypeScript.
severity: warning
```

Run configured rules with:

```bash
sg scan
```

For a one-off rule under development, avoid creating project configuration:

```bash
sg scan --inline-rules "$RULE_YAML" --report-style short path
```

Use `--json=compact` when another command will consume the results.

## Context and Selectors

Pattern snippets are parsed as complete programs. If the snippet lands in the wrong syntactic context, provide a valid enclosing construct and select the node that should match.

This C# rule matches a serialized field rather than accidentally parsing the declaration as a local variable:

```yaml
id: serialized-array-field
language: CSharp
rule:
  pattern:
    context: |
      class C {
        [SerializeField]
        private SomeType[] µFIELD;
      }
    selector: field_declaration
message: Found a serialized SomeType array field.
severity: info
```

Use `µNAME` as the single-node metavariable form when the target grammar rejects `$NAME` in identifier position. Verify the installed CLI's parse tree with `--debug-query=ast` before generalizing a contextual pattern.

## Rewrite Rule

```yaml
id: console-to-logger
language: TypeScript
rule:
  pattern: console.log($$$ARGS)
fix: logger.debug($$$ARGS)
message: Replace console.log with logger.debug.
severity: info
```

Use interactive review when applying fixes broadly.

## Constraints

When a plain pattern overmatches, add constraints rather than switching back to brittle text matching. Typical refinements include:

- Limit captures by nested pattern.
- Add relational checks such as inside/has/precedes/follows when supported by the installed ast-grep version.
- Split a large rule into multiple smaller rules when matching several syntax forms.

Prefer several independently testable rules over one rule that attempts to infer a cross-file behavior chain. Ast-grep has no call-graph or serialized-reference model; combine its results with file search and targeted reads.

## Config Habits

Place project rules where the repository already keeps ast-grep config if present. If no config exists, prefer adding a narrowly named rule file and a minimal `sgconfig.yml` only when the user wants a reusable rule. For one-off migrations, keep generated rule files temporary unless the user asks to keep them.

Always validate rules against representative positive and negative fixtures or real files before applying fixes across the repo. Check hidden and ignored-file coverage with `--inspect summary` when those paths are intentionally in scope.
