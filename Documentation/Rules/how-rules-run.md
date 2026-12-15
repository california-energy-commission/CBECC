# How rules run

A compiled ruleset is loaded with a project. The NRMF ruleset keeps several copies of the building model and attaches a clause to each one. The SFam ruleset has no copies of that kind; the program calls named rulelists at fixed stages instead. This page covers both, then shows what each analysis step runs.

## Transforms

A transform is a named copy of the building model. NRMF declares them in the year manifest. Analysis clones each copy from the one named after `From`, then runs the property-rule clauses for that copy. The `USER` copy is the model as entered. The later copies are the proposed and standard designs used for sizing and for the annual simulation. They matter because compliance compares those designs without overwriting the building the user entered: each copy can hold its own property values, and the simulation reads the annual copies. SFam has no transforms.

From `T24N_2025.txt`:

```
TRANSFORMATIONS  Simulate Proj:SimFlag
  USER u
  SIZING_PROPOSED zp  Or SIZING z  From USER
        EXCLUDE  VRFSys:ExcludeFromSizing
        EXCLUDE  AirSys:ExcludeFromSizing
        ...
        EXCLUDE  Hol
  SIZING_BASELINE zb  Or SIZING z  From SIZING_PROPOSED
        EXCLUDE  ...
        EXCLUDE  PVArray
        EXCLUDE  Battery
  ANNUAL_PROPOSED ap  Or ANNUAL a  From SIZING_PROPOSED
  ANNUAL_BASELINE ab  Or ANNUAL a  From SIZING_BASELINE
ENDTRANSFORMATIONS
```

How to read one line:

- `SIZING_PROPOSED` is the transform name. A property rule's `SIZING_PROPOSED` clause runs only while this copy is evaluated.
- `zp` is the prefix that reads a property from this copy while a different copy is being evaluated: `zp:SomeProperty`.
- `Or SIZING z` means a clause tagged `SIZING` also runs for this transform, unless a `SIZING_PROPOSED` clause sits above it in the same rule ([first match wins](rules.md#clauses)). `z` is the prefix that generic clause uses for "the sizing copy". `Or ANNUAL a` is the same for the annual copies.
- `From USER` clones this copy from the `USER` copy before its rules run.
- `EXCLUDE Class:Property` leaves out objects with that flag set. Some lines name only a class (`EXCLUDE Hol`, `EXCLUDE PVArray`). The baseline sizing copy excludes proposed-only objects such as `PVArray` and `Battery`.

| Transform | Prefix | Cloned from | Used for |
|-----------|--------|-------------|----------|
| `USER` | `u:` | The project the user edited | Defaults and checks on the entered model |
| `SIZING_PROPOSED` | `zp:` (or `z:`) | `USER` | Proposed-design sizing |
| `SIZING_BASELINE` | `zb:` (or `z:`) | `SIZING_PROPOSED` | Standard-design sizing |
| `ANNUAL_PROPOSED` | `ap:` (or `a:`) | `SIZING_PROPOSED` | Proposed annual simulation input |
| `ANNUAL_BASELINE` | `ab:` (or `a:`) | `SIZING_BASELINE` | Standard-design annual simulation input |

`Proj:RunAbbrev` in `Project-General.rule` stores the matching abbreviation (`"u"`, `"zp"`, `"zb"`, …) so a rule can tell which copy is running. Do not invent prefixes; only the ones declared in `TRANSFORMATIONS` exist.

The clause names on a property rule line up with these copies: `DEFAULT` (the user model), `SIZING`, `SIZING_PROPOSED`, `SIZING_BASELINE`, `ANNUAL`, `ANNUAL_PROPOSED`, `ANNUAL_BASELINE`. `CHECKCODE` and `CHECKSIM` are check passes, not copies. The full clause list is in [Rules](rules.md#clauses).

### REPORT

`REPORT` is a reserved clause, in the same family as `DEFAULT`, `CHECKCODE`, `CHECKSIM`, and `NRCCPRF`. The year manifest does not list it under `TRANSFORMATIONS`, and it has no prefix such as `zp:`. When the compiler reads `RULEFILES`, it builds a rulelist named `rl_REPORT` and puts every `REPORT` clause body into that list (`src/BEMProc/expRuleFile.cpp` in the 'CBECC core' repository).

Compliance Manager writes one CSV per enabled model report from that list. `ProcessModelReports` in `src/BEMCmpMgr/BEMCmpMgrCom.cpp` calls `Local_GenerateRulesetModelReport` in `src/BEMCmpMgr/BEMCmpMgr.cpp`:

- Once for each generated model. Before simulation when HVAC autosizing is off or OpenStudio is not called. After simulation and results retrieval when autosizing runs.
- For each enabled report. `ModelRpt_ALL` turns them all on. One `Proj:RuleReportType` symbol other than `None` turns on that report. The OptionsCSV flags are in [Dynamic model reports](../CLI/options-csv.md#dynamic-model-reports).
- Sets `Proj:RuleReportType` to that symbol and `Proj:RuleReportFileAppend` to the same enumeration value. The append string is the filename suffix, such as ` - Envelope.csv`.
- Evaluates `rl_REPORT` through `BEMPX_WriteFileFromRulelist`. Clauses that call `WriteToFile` fill the file. A write failure is logged, and analysis continues.
- Restores the previous `RuleReportType`.

The clauses are in `RulesetSrc/T24NRMF/Reporting-*.rule`. Each is a `RULE NEW` property with `INPUTCLASS NotInput`. The body checks `Proj:RuleReportType` so only the matching report writes. `ComponentIndex() = 1` writes a header once. `Proj:XFormFlag` tells the clause which copy is running: `1` proposed sizing, `2` baseline sizing, `3` proposed annual, `4` baseline annual. `SIZING_*` and `ANNUAL_*` clauses on `Proj:XFormFlag` in those same files store those values. SFam has no `REPORT` clauses.

A property rule's `REPORT` clause is in [Rules](rules.md#clauses).

## Ruleset labels

A whole rule can be limited with a `RULESETS` keyword, which lists manifest labels and must come first after the `RULE` line. If none of its labels is in the manifest's `LABELS`, the compiler skips the rule. If `RULESETS` is omitted, the rule is compiled into every ruleset.

`LABELS` in the manifest's `RULESET` block gives a single clause a finer switch. That is how one `.rule` file serves several code years. From `Analysis-Control.rule`:

```
DEFAULT : T24N_2013
  2013
DEFAULT : T24N_2016
  2016
DEFAULT : T24N
  2019
```

The token after the colon is a label. 2025 declares `T24N_2025` and `T24N`; older files also use `T24N_2013`, `T24N_2016`, and `S901G`. A clause with no label is the general clause for that phase. A clause whose label is not in `LABELS` is skipped. Of the rest, the first one in the rule wins, so the general clause goes last.

## What the rules produce

A run produces four kinds of results. Building-model values, simulation objects, and report objects are stored in the building data model (the classes and properties described by BEMBase, [BEMBase and enums](bembase.md)). Text emitted with `WriteToSimInput` is engine input, not a stored property. Errors and warnings are posted, not stored on the building.

A property rule's own clause stores its one property, or posts a check. Simulation input, report objects, and objects created or deleted on a copy come from a rulelist that a property rule calls, or from a list Compliance Manager calls.

1. **Values on the building model.** A property rule writes its one property on the copy that is running ([Transforms](#transforms)). `DEFAULT` writes the user model. Each sizing and annual clause writes that transform, proposed or standard. SFam has one model and writes it from named lists at each stage. `UNCHANGED` leaves the stored value alone.

   A rulelist can write those same properties, and it can create or delete objects on that copy. Budget-conversion lists build the standard design that way. The list runs when something calls it: from a property rule (often `Class:Action`, which stores only what `EvalRulelist` returns), from another list, or from Compliance Manager outside the ruleset ([Calling a list](rulelists.md#calling-a-list)). SFam analysis is those outside calls. A later write to the same property on the same copy replaces the earlier one, so a list that runs after a property rule replaces what the rule stored, and a later property-rule clause replaces what the list stored. A normal list (`0 0 0 0`) leaves a user- or library-defined value in place; the first flag `1` writes over it ([The four flags](rulelists.md#the-four-flags)). For example, `Proj:Action` in `ModelBackwardCompatibility.rule` calls `ForceReset_Proj_WeatherStation` from `DEFAULT`, and that list replaces `Proj:WeatherStation`. The order of property rules against each other inside one phase is not specified here.

2. **Simulation input.** From the annual copies, `Rules_CSE_Simulation*` and `Rules_E+_Simulation*` set properties on simulation objects (`cseZONE`, `cseRSYS`, …). Some rules also emit engine text with `WriteToSimInput`.

3. **Report objects.** After results, rulelists and `CreateComp` fill the compliance-report objects. CF1R is the single-family Certificate of Compliance. NRCC is the nonresidential Certificate of Compliance. LMCC is the multifamily Certificate of Compliance. `NRCCPRF` clauses run before the NRCC-PRF XML export. CSV model reports are a separate product: `REPORT` clauses write them with `WriteToFile` while `rl_REPORT` runs. See [REPORT](#report).

4. **Errors and warnings.** `CHECKCODE`, `CHECKSIM`, and `PREANALYSISCHECK` post them with `PostError` and `PostWarning`. An error stops compliance. A warning is recorded and the run continues. These clauses do not store a property.

`DESCRIPTION`, `INPUTCLASS`, `OPTION`, range keywords, and `RESETS` are not results of a run. They describe the property for the UI. See [Rules](rules.md).

## Analysis steps (NRMF)

Compliance Manager in the 'CBECC core' repository (`src/BEMCmpMgr/BEMCmpMgrCom.cpp`) runs NRMF analysis in numbered steps. OptionsCSV `AnalysisThruStep` stops after a given step; see [OptionsCSV](../CLI/options-csv.md).

| Step | What runs |
|-----:|-----------|
| 1 | Init: `DEFAULT`, `PREANALYSISCHECK`, `CHECKSIM`, `CHECKCODE` |
| 2 | `SIZING_PROPOSED` / `SIZING_BASELINE` clauses (`zp` / `zb`) |
| 3–4 | Generate and simulate the sizing models. CSV model reports (`rl_REPORT`) for each sizing model |
| 5 | `ANNUAL_PROPOSED` / `ANNUAL_BASELINE` clauses (`ap` / `ab`) |
| 6–7 | Annual simulation, results, unmet load hours. CSV model reports (`rl_REPORT`) for each annual model |
| 8 | Compliance report generation (`NRCCPRF` clauses run before the NRCC-PRF XML export) |

Steps 3–4 and 6–7 write the CSV model reports. Step 8 writes the compliance report. See [REPORT](#report).

Rulelists in `RULELISTFILES` are not transforms. Compliance Manager and other rules call them by name with `EvalRulelist`: CSE input, California Utility Allowance Calculator (CUAC), batch defaulting, CF1R, and `CheckSubsetFileHashes`. That hash check compares the subset table files on disk with the hashes stored at compile time. The packs and the status codes are in [Subsets](tables-and-libraries.md#subsets). To find out when one runs, search for its name in `BEMCmpMgrCom.cpp` or for `EvalRulelist( "…" )` in the `.rule` files. SFam calls the same list from `BEMCmpMgrRes.cpp`.

## Analysis stages (SFam)

There is no `TRANSFORMATIONS` block. `src/BEMCmpMgr/BEMCmpMgrRes.cpp` evaluates named lists at fixed stages: `ProposedInput` and its `ProposedInput_*` pieces, model checks, proposed-model prep, CSE simulation, budget conversion, results, and CF1R. The stage name prefixes are in [Rulelists](rulelists.md#stage-names).
