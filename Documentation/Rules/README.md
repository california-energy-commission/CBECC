# CBECC Rules Language

Developer documentation for creation and maintenance of the rules under [`RulesetSrc/`](../../RulesetSrc/).

CBECC rules manage the creation of valid `standard` (a.k.a. "baseline") and `proposed` models for determining compliance with California's Building Energy Efficiency Standards (Title 24, Part 6). A user describes the building using CBECC or other certified software. These rules default and check that description, build a proposed model and a standard (baseline) model from it, write input for the simulation engines (California Simulation Engine (CSE) and EnergyPlus), and fill the compliance report. The same source also drives the CBECC software Windows GUI: screens, tooltips, enumerations, and range checks.

## Other Documentation Sources

This is not Alternative Calculation Method (ACM) or Standards text, not the CBECC user manuals. [add alternative sites]

- Command line interface: [CLI](../CLI/README.md). 
- Use and operation of the CBECC Ruleset Compiler, Compliance Manager, and UI configuration are in [Core](../Core/README.md)

Compliance Manager is the analysis driver in the CBECC core. It runs transforms, stages, and named rulelists.

## Terms


| Term              | Meaning                                                                                                                                                                                                                                                                   |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Ruleset**       | Two forms: source, and a compiled binary used at runtime by CBECC. Ruleset source is compiled for building categories (e.g. nonresidential/`NRMF` or single family `SFam`) and a given code year, and selectable by users in the GUI or passed to the CLI as an argument. |
| **NRMF**          | The nonresidential and multifamily ruleset. Source is in `RulesetSrc/T24NRMF/`. Year lists are `T24N_*.txt`.                                                                                                                                                              |
| **SFam**          | The single-family ruleset. Source is in `RulesetSrc/T24SFam/`. Year lists are `Rules-*.txt`.                                                                                                                                                                              |
| **Schema**        | The list of building object types (classes) and their fields (properties).                                                                                                                                                                                                |
| **BEMBase**       | The schema source files (`BEMBase*.txt`), and the compiled schema `.bin` that the manifest names.                                                                                                                                                                         |
| **Year manifest** | The file list for one code year. The compiler starts here and compiles only the listed files.                                                                                                                                                                             |
| **Property rule** | One `RULE` or `RULE NEW` block for a single `Class:Property`.                                                                                                                                                                                                             |
| **Rulelist**      | A named list of assignments. Something must call the list by name to run it.                                                                                                                                                                                              |




## Three source folders

The separate single-family and nonresidential CA compliance tools were merged into a single application called `CBECC` during the 2022 code cycle; `CBECC` is now a single application that ships two rulesets, plus a third library that contains common elements.


| Directory                                         | Building types                                            | Came from |
| ------------------------------------------------- | --------------------------------------------------------- | --------- |
| [`RulesetSrc/T24NRMF`](../../RulesetSrc/T24NRMF/) | Nonresidential and multifamily                            | CBECC-Com |
| [`RulesetSrc/T24SFam`](../../RulesetSrc/T24SFam/) | Single family                                             | CBECC-Res |
| [`RulesetSrc/shared`](../../RulesetSrc/shared/)   | Rules, schema, enums, and tables both rulesets compile in | Both      |


The year in a manifest name is the code cycle it implements. `T24N_2025.txt` and `Rules-2025.txt` are the 2025 Standards. `T24N_2028.txt` and `Rules-2028.txt` are the next cycle. These folders still hold `T24N_2019.txt`, `T24N_2022.txt`, and `Rules-2022.txt`, plus `Rules-2025-x86.txt`, a second 2025 single-family manifest.

## Two ways to write rules

The same building model is written in two syntaxes. Which syntax a file uses depends on the ruleset and on which list in the year manifest names the file.


| Style                  | Where                                                                 | Shape                                                                                       | Page                      |
| ---------------------- | --------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------- |
| Rules (property rules) | `T24NRMF` `RULEFILES`                                                 | One `RULE Class:Property` … `ENDRULE` block per property, with a clause for each model copy | [Rules](rules.md)         |
| Rulelists (procedural) | All of `T24SFam`, most of `shared`, and the `T24NRMF` `RULELISTFILES` | Named `RULELIST`s of `Class:Property = { expression }` assignments, run when called         | [Rulelists](rulelists.md) |


Multifamily is analyzed by the `T24NRMF` ruleset, but its residential objects (`ResProj`, `ResZn`, `ResHVACSys`, …) still run the shared residential rulelists. That is why both styles meet in one compiled ruleset. Do not mix them inside one file.

Both styles write the building's stored values. See [What the rules produce](how-rules-run.md#what-the-rules-produce).

## Pages

Read in this order the first time.

1. [Structure](structure.md): source folders, year manifests, file types, naming, and adding a file. Terms used on that page are defined there; shared terms are in [Terms](#terms) above.
2. [How rules run](how-rules-run.md): model copies (transforms), labels, what runs at each analysis step, and how property rules and rulelists write the same stored values. The subset file-hash check is there too. The subset files are in [Tables and libraries](tables-and-libraries.md#subsets).
3. [Rules](rules.md): what developers call a rule (formally a property rule), `RULE` / `RULE NEW`, clauses, metadata keywords, `INPUTCLASS`, `RESETS`, and file layout.
4. [Rulelists](rulelists.md): `RULELIST` shape, the four flags, `EvalRulelist`, and stage names.
5. [Expressions](expressions.md): literals, operators, `if` / `switch`, property paths, and data status.
6. [Functions](functions.md): built-in functions by task, with an appendix of every registered name.
7. [Tables and libraries](tables-and-libraries.md): inline and CSV tables, `TABLELIST`, rule subsets, and library objects.
8. [BEMBase and enums](bembase.md): the class/property schema and enumeration files.
9. [Screens and side files](screens-and-side-files.md): screens, tooltips, RTF help, and the single-family `Datatype` / `Ranges` / `Symbols` / `Resets` / `MaxChild` / `UniqueAssignments` files.
10. [Compile](compile.md): compile batches, logs, the shared path, and what ends up in the `.bin`.



## Templates and examples

Start from a template when adding a rule. The syntax example is one inline table lookup, written out in full.

- [Templates/](Templates/README.md): `TypicalRule.rule` for an ordinary property, `BlankRule.rule` with every keyword and clause, and `BlankRuleList.rule`.
- [Syntax Examples/Table Lookup Syntax.rule](Syntax%20Examples/Table%20Lookup%20Syntax.rule): an inline table lookup.



## Tools

The only authoring tool checked in with the rules is a syntax highlighter for `.rule` files.

- [`Utils/vsce/cbecc-rule-formatter`](../../Utils/vsce/cbecc-rule-formatter/): VS Code syntax highlighting for `.rule` files. It is a highlighter, not a compiler.



## Omissions

The pages above leave these topics out on purpose:
- Behavior of every built-in function. [Functions](functions.md) gives argument counts for all of them, but describes behavior only where call sites show it.
- The sequence of property rules relative to each other inside one transform. [What the rules produce](how-rules-run.md#what-the-rules-produce) covers a rulelist running at the `EvalRulelist` call, and a later write to the same property on the same copy replacing the earlier one.
- Screen control types marked "not yet implemented" in the screens header.

