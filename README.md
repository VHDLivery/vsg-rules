# VSG Rules

Shared configuration for the [VHDL Style Guide](https://github.com/jeremiah-c-leary/vhdl-style-guide)
(VSG). Use [`vsg.yml`](vsg.yml) to apply a consistent VHDL coding style across
projects, both locally and in CI.

## Usage

Install VSG and clone this repository:

```sh
python -m pip install 'vsg==3.36.0'
git clone https://github.com/VHDLivery/vsg-rules.git
```

Pass the configuration and one or more VHDL files to VSG:

```sh
vsg -c vsg-rules/vsg.yml -f path/to/design.vhd
```

Use the latest shared rules locally and in CI. In CI, check out the default
branch of this repository alongside your project and use the same command with
your project's source paths. Update the local rules checkout before running lint.

## Changes from the VSG defaults

This configuration uses VSG 3.36.0's default rules with the overrides below.
The rule IDs match the diagnostics printed by VSG.

| Area | Rules | Behavior in this repository |
| --- | --- | --- |
| Declaration prefixes | `type_015`, `subtype_004`, `variable_012`, `generic_020`, `constant_015`, `process_036`, `signal_008` | Enable the prefix checks. Use `t_` for types, `st_` for subtypes, `v_` for variables, `GC_` for generics, `C_` for constants, `p_` for process labels, and either `r_` or `s_` for signals. |
| Identifier case | `constant_004`, `generic_007`, `generic_map_002` | Use uppercase for constant declarations, generic declarations, and generic names in maps. VSG defaults to lowercase for these rules. |
| Use clauses | `indent.tokens.use_clause.keyword` | Keep `use` clauses at the current indentation level, both after a matching `library` clause and when no matching clause exists. The default adds one level. |
| Context references | `context_ref_001` | Disable the indentation check on the `context` keyword in a context reference. |
| Positional array constants | `constant_016` | Allow consecutive positional elements on the same line in multiline array constants. Named associations still require a line break after a comma. |
| Instantiation | `instantiation_034` | Require direct entity instantiation. The default requires component instantiation. |
| Loop spacing | `loop_statement_201`, `loop_statement_202` | Disable the vertical spacing checks immediately inside a loop, after `loop` and before `end loop`. |
| Closing pragmas | `pragma_402` | Require a blank line above a closing pragma. The default disallows it. |
| Procedure spacing | `procedure_200` | Allow a comment immediately above a procedure specification in place of the default blank line. |
| Type spacing | `type_010`, `type_011` | Disable the vertical spacing checks immediately before and after type declarations. |
| Variable declarations | `variable_007` | Permit variable declarations without an explicit initial value. |
| Unbounded array types | `unbounded_array_definition_100` | Require a space after `array`, as in `array (...)`. The default requires zero spaces. |

The file also explicitly records the VSG 3.36.0 defaults for function and
procedure signatures (`function_019` and `procedure_013`). Keep the opening
parenthesis on the signature line, put each interface element on its own line,
and put the closing parenthesis on a new line.

### Changes since the first shared configuration

The first committed [shared configuration](https://github.com/VHDLivery/vsg-rules/blob/9065c1c/vsg.yml)
set generic case, indentation, signature layout, whitespace, and variable
initialization policy. Later changes allowed compact positional array
constants, required direct entity instantiation and blank lines above closing
pragmas, and introduced the declaration prefix checks and uppercase constant
names.

## License

This configuration and its documentation are licensed under the
[MIT License](LICENSE). VSG is distributed separately under the
[GNU General Public License v3](https://github.com/jeremiah-c-leary/vhdl-style-guide/blob/master/LICENSE).