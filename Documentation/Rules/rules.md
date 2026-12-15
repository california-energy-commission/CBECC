# Rules

When developers say "a rule," this is what they mean. The formal name is a property rule: one `RULE Class:Property` … `ENDRULE` block that belongs to a single property on the building. The block is that property's definition for the project — who may set it, its default, the value on each model copy, and its checks. `RULE` attaches those clauses to a property that already exists. `RULE NEW` adds the property as well. This is the style used throughout `RulesetSrc/T24NRMF` and listed under `RULEFILES` in its manifest.

A rulelist is something else. It is a named procedure of many assignments, and it runs only when something calls it by name. The single-family ruleset is written entirely as rulelists. NRMF uses them for shared residential logic, simulation input, and reports. See [Rulelists](rulelists.md). A call from a property rule writes the list's own properties at that moment ([What the rules produce](how-rules-run.md#what-the-rules-produce)). Do not mix the two styles in one file.

This page is the specification for a rule. The templates follow it:

- [`Templates/TypicalRule.rule`](Templates/TypicalRule.rule): the common shape for a property already in BEMBase.
- [`Templates/BlankRule.rule`](Templates/BlankRule.rule): a `RULE NEW` with every keyword and clause, each marked `RULE NEW only`, `RULE/RULE NEW`, or `RULE only`.

Compiler behavior cited here is from `src/BEMProc/expRuleFile.cpp` in the 'CBECC core' repository and was checked with `BEMCompiler25.exe`.

## RULE and RULE NEW

`RULE Class:Property` attaches clauses to a property that already exists in BEMBase.

`RULE NEW Class:Property` also declares the property. `DATATYPE` is `String`, `Integer`, `Float`, `Enumeration`, or the name of an object class. Naming a class makes the property a reference that only that class may fill. An enumeration's symbols come from its `OPTION` block. `RULE NEW` is how rulesets add intermediate results (fan-power indexes, debug timers, flags) without editing BEMBase.

From `Project-General.rule`:

```
RULE Proj:GeometryInpType
  DESCRIPTION
    "Whether building geometry inputs are in full 3D (detailed) vs. just areas/azimuths (simplified)."
  INPUTCLASS
    Optional
  OPTION
    Detailed
    Simplified
  DEFAULT
    "Detailed"
  SIZING
    u:GeometryInpType
  ANNUAL
    u:GeometryInpType
ENDRULE
```

A rule can name a parent chain when the same child class exists under more than one parent:

```
RULE AirSys:AirSeg:Fan:FlowEff
```

Inside that rule, a bare name such as `FlowCap` is the fan's own property. See [Expressions](expressions.md#property-paths).

## Clauses

The body is a sequence of keywords, each starting a clause. A clause body is one expression: it produces the value to store, or the reserved value `UNCHANGED` or `UNDEFINED`. No braces.

| Clause | What it does |
| -------- | -------------- |
| `DEFAULT` | Value used when the user model does not provide one |
| `PREANALYSISCHECK` | Runs before analysis. `ResProj:Action` in `Project-Multifamily.rule` uses it to call `EvalRulelist( "ProposedModelCodeCheck" )` |
| `SIZING`, `SIZING_PROPOSED`, `SIZING_BASELINE` | Value on the sizing copies. See [Transforms](how-rules-run.md#transforms) |
| `ANNUAL`, `ANNUAL_PROPOSED`, `ANNUAL_BASELINE` | Value on the annual copies |
| `CHECKCODE` | Code checks before simulation. Posts errors or warnings. Does not change the model |
| `CHECKSIM` | Simulation readiness checks. Posts errors or warnings. Does not change the model |
| `NRCCPRF` | Runs after results, before the NRCC-PRF (performance) XML export |
| `REPORT` | Writes a CSV model report. The compiler puts the clause in the rulelist `rl_REPORT`. See [REPORT](how-rules-run.md#report) |
| `RESETS` | Which user inputs to clear when this property is edited in the UI. See [Resets](#resets) |

The clause names that select a model copy are the transforms in the manifest's `TRANSFORMATIONS` block. The original templates used `PROPOSED`, `PROPOSEDSIZING`, `BASELINE`, and `BASELINESIZING`. Current manifests do not define those names, so the compiler does not treat them as clauses.

For each model copy the first matching clause wins, and the compiler skips later ones. Put `SIZING_PROPOSED` or `SIZING_BASELINE` above `SIZING`. One placed after `SIZING` is skipped, and the compile log shows `Skipping inclusion of rule expression`. The same applies to `ANNUAL`.

A clause can be limited to one ruleset label ([Ruleset labels](how-rules-run.md#ruleset-labels)). From `Analysis-Control.rule`:

```
SIZING_PROPOSED : T24N
  if( IsExhSys > 0 )
  ...
SIZING_PROPOSED : S901G
  if( IsExhSys > 0 )
  ...
```

By the same first-match rule, a labelled clause goes above the unlabelled clause for the same copy. Metadata keywords take labels too (`INPUTCLASS : T24N` in `Building-General.rule`).

Use `CHECKCODE` for Standards and ACM rules. Use `CHECKSIM` when a missing or invalid value would break the simulation. Both either call `PostError` / `PostWarning` or return `UNCHANGED`. From `HVACSecondary-Fan-Exhaust-T24N_2019.rule`:

```
CHECKCODE
  if( HasUnknownHVAC = 0 .AND.
      ExhFlow > 0 .AND. LocalCompAssigned( ExhSysRef ) .AND. ExhSysPwrIdx = 0 )
  then
    PostError("ThermalZone '%s' has a design exhaust flow > 0, but the
               system fan power of exhaust system '%s' is 0.",
               Name, ExhSysRef:Name)
  else UNCHANGED
  endif
```

A `PostError` keeps compliance from completing. A `PostWarning` is recorded and analysis continues. `Ranges.txt` draws the same line between `ERROR` and `WARNING`.

`REPORT` writes one piece of a CSV model report. The compiler always builds the rulelist `rl_REPORT` from these clauses. The year manifest does not declare `REPORT` under `TRANSFORMATIONS`, and the clause has no prefix. How Compliance Manager runs that list is in [REPORT](how-rules-run.md#report). From `Proj:ProjRpt` in `Reporting-EnvelopeDet.rule`:

```
REPORT
  if( ComponentIndex() == 1 )
  then
    if( Proj:RuleReportType == "ModelRpt_Envelope" )
    then
      WriteToFile( "General Information\nProject Address,City,ZipCode,ClimateZone,Compliance Software,Compliance Manager,RulesetFile Name,Compliance Type\n" )
    else UNCHANGED
    endif
  else UNCHANGED
  endif
```

`ComponentIndex() == 1` writes the header once. The `RuleReportType` test limits the write to the envelope report. Other `Reporting-*.rule` files follow the same shape.

## Describing the property

These keywords carry metadata, not a computed value. The UI and the SDD (Standards Data Dictionary) input-data export read them. The building-description schema is used for project XML exchange. All of them work in `RULE` and `RULE NEW` unless the table says otherwise.

| Keyword | Meaning |
| --------- | --------- |
| `RULESETS` | Manifest `LABELS` this rule applies to, one per line (`T24N`, `S901G`). `S901G` is ASHRAE 90.1 Appendix G. It must be the first keyword after the `RULE` line. Omitted means every ruleset |
| `DESCRIPTION` | ACM or SDD definition, as a quoted string |
| `HELP` | Applicability and other guidance, as a quoted string |
| `REFERENCE` | Phased out. Was a document and section, such as `ACM-5.7.1` |
| `PREVIOUSNAMES` | `RULE` only; the compiler ignores it on a `RULE NEW`. Names this property had in earlier rulesets. A listed name cannot be a rule-block keyword such as `DESCRIPTION` or `HELP` |
| `DATATYPE` | `RULE NEW` only. `String`, `Integer`, `Float`, `Enumeration`, or an object class |
| `LONGFORM`, `SHORTFORM` | `RULE NEW` only. `LONGFORM` sets the CamelCase long name; `SHORTFORM` sets the short name. Current rules use `LONGFORM` |
| `UNITS` | Units of the numeric values. Must match the data-model XML schema. On a `RULE NEW` it makes the property `Float`; an `Integer` gets a compile warning |
| `OPTION` | Enumeration symbols, one per line. If the property also has a BEMEnums list, `OPTION` wins. Every symbol in the block is always available |
| `INPUTCLASS` | Who may set the property and whether analysis can run without it. Values below |
| `MINIMUM`, `MAXIMUM` | For `Float` or `Integer`. A value outside the range is a run-time error and the model is not compliant |
| `COMMONMINIMUM`, `COMMONMAXIMUM` | For `Float` or `Integer`. A value outside the range asks the user for supporting documentation |
| `REPORTPRECISION` | Decimal places written to `AnalysisResults.xml` for the proposed and standard models. `-9` means unused; `3` is `0.xxx`, `0` is `x`, `-1` is `x0`, `-2` is `x00` |

`REFERENCE` is being phased out. The compiler still accepts it. Do not add it to a new rule. When you edit a rule that still has one, remove it. The value names an ACM section, and those section numbers change, so a stale reference misleads the next reader.

### INPUTCLASS

`INPUTCLASS` says who may set the property and whether analysis can run without a value.

| Class | Meaning |
| ------- | --------- |
| `Compulsory` | User must enter it when the object exists; prompted at create. Analysis cannot run until it is set. Included in the SDD input export. |
| `Required` | User must enter it when the object exists. Analysis cannot run until it is set. Included in the SDD input export. |
| `CondRequired` | Required only in some configurations; a `CHECKCODE` or `CHECKSIM` error enforces the condition. Included in the SDD input export. |
| `Optional` | User may enter it. Included in the SDD input export. |
| `Default` | Rules or BEMEnums supply a value; user may override. Included in the SDD input export. |
| `CriticalDefault` | Not supported; no current rule uses it |
| `Prescribed` | User cannot enter it in normal UI (Research mode excepted; Research mode unlocks developer inputs). Rules or the program set it on the model. Omitted from the SDD input export that excludes prescribed properties. |
| `NotInput` | Not allowed as ruleset input, or intermediate / simulation / report only. Omitted from the SDD input export. |

`NotInput` takes optional items for backward compatibility with older input files:

| Item | Effect when the property appears in an input file |
| ------ | --------------------------------------------------- |
| `AllowUIReset` | Not logged. This is the default |
| `ErrorIfInput` | Error; analysis cannot run |
| `IgnoreUserInput` | The value is ignored |
| `"quoted message"` | The message is written to the project log |

In SFam the input class is a row in `Datatype.txt`, not a clause. See [Screens and side files](screens-and-side-files.md#datatypetxt).

## Resets

`RESETS` clears user input when a property is edited in the UI. It does not run when a third-party tool runs the analysis. Every property named in the clause is on the same object as the rule and is defined in BEMBase. A `RULE NEW` property is not found, even one declared in an earlier file; the compile log reports `Unrecognized RESETS property`.

```
RESETS
  ResetTheFollowingWhenThisIsModified
    Property1
    Property2
  ResetThisWhenTheFollowingIsModified
    Property3
```

`ResetTheFollowingWhenThisIsModified` is the default direction: editing this rule's property clears the listed ones. `ResetThisWhenTheFollowingIsModified` is the reverse: editing a listed property clears this one (`Building-General.rule` uses it). A bare list with neither keyword is read as the first form. SFam expresses the same thing in `Resets.txt`.

## A small rule, end to end

`Proj:IsDetailedGeometry` in `Project-General.rule` derives a 0/1 flag from the enumeration above, then copies it forward:

```
RULE NEW Proj:IsDetailedGeometry
  DATATYPE
    Integer
  DESCRIPTION
    "Boolean (0,1) indicating whether or not detailed geometry is selected."
  INPUTCLASS
    NotInput
  DEFAULT
    if( GeometryInpType = "Detailed" )
    then 1
    else 0
    endif
  SIZING
    u:IsDetailedGeometry
  ANNUAL
    u:IsDetailedGeometry
ENDRULE
```

`u:IsDetailedGeometry` reads the user-model value, so the sizing and annual copies do not recompute it.

## File conventions

A property-rule file has its own naming, comment, and line-wrapping conventions, separate from the syntax inside each rule.

- `;` comments in the templates are instructions; delete them. `//` comments stay in the finished file.
- Do not put a `;` comment on the `RULE` line; the compiler reads it as rule text. Production files use `//` there.
- `DATATYPE`, `LONGFORM`, `SHORTFORM`, `PREVIOUSNAMES`, `MINIMUM`, `MAXIMUM`, `COMMONMINIMUM`, `COMMONMAXIMUM`, `RESETS`, and `NotInput` followed by items read every line up to the next keyword, comment lines included. Comments between one of them and the next keyword become part of the value: a comment after `DATATYPE` is an `Unrecognized Data Type` error, and one after `LONGFORM` silently becomes part of the long name. Clause bodies, `DESCRIPTION`, `HELP`, `OPTION`, `UNITS`, and `REPORTPRECISION` can be followed by comments.
- Rule files use `.rule`. The name is `<AcmSection>-<Description>.rule`, CamelCase, no spaces, for example `HVACSecondary-CoolingCoil-General.rule`.
- The first line names the ACM section. A CEC license block follows, then the list of building descriptors the file covers.
- Each group starts with a section banner (`// ---------- Section …`) and a descriptor heading of at least ten asterisks (`// ********** Name …`).
- Keep lines inside a rule block to about 80 characters.
- `// TO DO:` marks unfinished work. `// ISSUE:` marks a ruleset or program feature the rule is waiting on.

Comment, case, and line rules shared with rulelists are in [Expressions](expressions.md#comments-case-and-layout).
