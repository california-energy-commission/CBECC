# Rulelists

A rulelist is an ordered, named group of assignments that runs when something calls it. All of `RulesetSrc/T24SFam` is written this way, as are most files in `RulesetSrc/shared`. The NRMF manifest compiles the shared lists through `RULELISTFILES`, because multifamily analysis still runs the residential lists.

The format is specified in Section 4 of the header of `RulesetSrc/T24SFam/Rules-2025.txt`. The blank template is [Templates/BlankRuleList.rule](Templates/BlankRuleList.rule).

## Shape

A rulelist is a named block of assignments. Each assignment has a required id string, a property, and an expression in braces.

- The quoted string after `RULELIST` is the name other code passes to `EvalRulelist`.
- Each rule is `"id string"  Class:Property[index] = { expression }`. The quoted id is required. The compile log prints it as `Rule L#.R#, Line N: id string`: L# is the list index, R# is this rule's index in the list, and N is the source line.
- The expression is in braces. Property-rule clauses have no braces; rulelist expressions always do, even for a constant (`Proj:EnergyCodeYearNum = { 2025 }`).
- `[index]` is required for an array property and not allowed otherwise. Indexes are 1-based.
- The list ends with `END`.

On the right-hand side, a bare name is a property of the object being set. Paths are in [Expressions](expressions.md#property-paths).

From `T24SFam/Rules_Default_OtherZone.rule`:

```
RULELIST "ProposedInput_OtherZone" 0 0 0 0

   "Default OtherZone:VentSpcFunc"     OtherZone:VentSpcFunc  =
      {  if (SpcFunc < 200) then  "NA"
         else  SpaceFunctionData:VentSpcFuncDef( "FuncType", EnumString( SpcFunc ) )
         endif  }

   "Set OtherZone:IsGarage"     OtherZone:IsGarage =
      {  switch (SpcFunc)
            case  242 :  1
            case  243 :  1
            case  244 :  1
            default   :  0
         endswitch  }
   ...
END
```

### Repeating a rule with `for:`

A rule can expand over a range before the left-hand side. `#Name` in the property path takes each value in turn. From `shared/Rules_CUAC.rule`:

```
"set UtilityRate:Bin1-5SeasonalCost[1-2]"  for:#S=(1to2)  for:#Bin=(1to5)  UtilityRate:Bin#BinSeasonalCost[#S]  =
```

Other uses: `for:#S=(1to10)` in `T24NRMF/Rules_LoadModelAdjustments.rule`, and `for:#ZGM=(2to20)` in `shared/Rules_CSE_Simulation_ResHVAC.rule`.

## The four flags

Four integers, each `0` or `1`, follow the list name. Read them as: overwrite user input, allow re-eval, tag as user-defined, suppress resets. From the `Rules-2025.txt` header:

| Position | Role | `0` | `1` | Added in struct version |
|---------:|------|-----|-----|-------------------------|
| 1 | Overwrite | Skip library- or user-defined values (except `NotInput`; normal defaulting) | Evaluate every rule | — |
| 2 | Re-eval | Evaluate the list once | Allow more than one evaluation (library imports during the list) | 2 |
| 3 | Status tag | Writes are ruleset-defined | Writes are user-defined | 3 |
| 4 | Resets | Normal `Resets.txt` / `RESETS` run | Suppress resets for this list | 5 |

A normal defaulting list is `0 0 0 0`. A list that overwrites user input, marks the result as user input, and skips resets is `1 0 1 1`, as in `RULELIST "ComMFam_BackwardCompat"  1 0 1 1` (`Multifam-BackwardCompatRuleLists.rule`, used only by `T24N_2022.txt`).

## Reserved results

The manifest header defines three reserved values, shared with property rules:

| Word | Effect |
|------|--------|
| `NONE` | The reference property points at no object |
| `UNCHANGED` | This rule does not modify the property |
| `UNDEFINED` | The property is cleared (no valid input or default) |

Setting a property to `UNDEFINED` also sets its data status to 4 (`BEMS_RuleDefined`). `Rules_Default_Shell.rule` labels such assignments "Toggle … status to rule-defined".

## Calling a list

`EvalRulelist( "ListName" )` runs a list from a property rule, from another rulelist, or from Compliance Manager outside the ruleset. The list writes the properties on the left of its assignments. A later write to the same property on the same copy replaces the earlier one ([What the rules produce](how-rules-run.md#what-the-rules-produce)). When the caller is a property rule, that rule stores only the value `EvalRulelist` returns.

A second argument, `EvalOption`, chooses which objects the list runs on. Omitting it is the same as `0`. The engine accepts `0`, `1`, or `2` (`src/BEMProc/expRule.cpp`, `BF_EvalRules`, in the CBECC core repository). The ruleset source does not describe the argument.

| Value | The list runs on |
|------:|------------------|
| `0` | Every object of each assignment's class |
| `1` | Only the object the calling rule is evaluating. Assignments for a different class are skipped |
| `2` | Only the local object: the object the assignment is writing, after indirections |

```
EvalRulelist( "Default_BatchRuns_Simplified", 1 )
```

`GenerateModel.rule` passes `1` so the list stays on the object being defaulted. `Battery.rule` omits the argument, so the list runs on every object of each assignment's class.

A third argument, a string `"Obj:Prop"`, stores the calling rule's primary object in that property before the list runs. Current ruleset source does not pass it.

Do not call a transform name (`ANNUAL_PROPOSED`) as if it were a rulelist.

`CreateComp( Class, "Name", "RuleList" )` creates an object and evaluates the named list on it. From `shared/CF1RPRF01E_Master.rule`:

```
ResProj:Action = { CreateComp( cf1rComplianceDocumentPackage, "CF1RCompDocPckg", "CF1RPRF01E_Init_cf1rComplianceDocumentPackage" ) }
```

## Stage names

Compliance Manager calls some lists at fixed stages, so list names follow the stage. Prefixes in current source:

| Name prefix | Stage |
|-------------|-------|
| `ProposedInput`, `ProposedInput_*` | Defaults on the model the user entered |
| `PostProposedInput_*` | A second pass after proposed-input defaulting |
| `ProposedModelCodeCheck`, `ProposedModelSimulationCheck` | Model checks (`Rules_ModelChecks.rule`, `shared/Rules_ResModelChecks.rule`) |
| `ProposedModelCodeAdditions`, `ProposedCompliance` | Proposed-model prep (`Rules_ProposedModelPrep.rule`, `shared/Rules_ResProposedModelPrep.rule`) |
| `ForceReset_*`, `ForceDefault_*`, `Blast_*` | Overwrite or clear a previous value |
| `BudgetConversion*` | Build the standard design |
| `CSE_SimulationPrep_*`, `CSE_Simulation*` | Create and fill CSE objects |
| `Create_*` | Create objects |
| `SetReportKeys`, `CF1R*` | Fill the compliance report |

In NRMF, the same mechanism carries CSE, CUAC, batch, file-hash, and report lists. The rest of NRMF uses property rules.

## Rulelist or property rule

Use this when choosing which syntax a new file should be written in.

| Task | Use |
|------|-----|
| Metadata, default, and checks for one NRMF property | `RULE` |
| A calculated NRMF property that is not in BEMBase | `RULE NEW`, or a BEMBase property plus a `RULE` |
| A stage of analysis: default a whole HVAC tree, write CSE input, fill CF1R | `RULELIST` |
| Any rule in `T24SFam` | `RULELIST` |
| Residential logic shared by SFam and NRMF multifamily | `RULELIST` in `shared/`, listed from both manifests |

Do not put `RULE` … `ENDRULE` blocks in a rulelist file, or `{ }` assignments in a `RULE` body.
