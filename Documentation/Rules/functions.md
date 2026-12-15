# Functions

Built-in functions are registered in `functable[]` in [`src/BEMProc/expFormula.c`](https://github.com/CBECC-software/cbecc/blob/master/src/BEMProc/expFormula.c) in the 'CBECC core' repository. That file is not in this repository. Argument counts below come from that table; behavior comes from call sites in `RulesetSrc`. Where a function's behavior is not visible from a call site, read one before using it.

Function names are case-insensitive. Each also has a `#` alias (`#IVA` for `IfValidAnd`); use the long name in new rules. An argument count of "var" means the compiler accepts a range, not any number.

Operators, paths, and data status are in [Expressions](expressions.md).

## Guards and validity

These calls test whether a property has a value, or substitute a fallback, before a later expression reads it.

| Call | Behavior |
|------|----------|
| `IfValidAnd( condition, … )` | Evaluates the condition only when the properties it reads have values. Returns 1 if the comparison is true, 0 if it is false or either side is undefined. The required wrapper around a comparison that might see an undefined property |
| `ValidOr( value, fallback )` | `value` if defined, else `fallback` |
| `LocalValid( Prop )`, `ParentValid`, `Parent2Valid`, `Parent3Valid`, `GlobalValid` | The property's value if it has one; undefined otherwise |
| `LocalCompAssigned( Ref )`, `ParentCompAssigned`, `GlobalCompAssigned` | `Local` and `Parent` return the referenced object's class index if the reference points at an object; `Global` returns 1. Otherwise 0. Prefer this to a status test when the user can choose `- none -` |
| `LocalIsDefault( Prop )`, `ParentIsDefault` | 1 if the stored value came from a default, otherwise 0 |
| `LocalStatus( Prop )`, `ParentStatus`, `GlobalStatus` | Numeric data status, not a 1/0 flag. Thresholds are in [Data status](expressions.md#data-status) |
| `LocalSymbolInvalid` | 1 if an enumeration selection is not a legal symbol, otherwise 0 |
| `CompExists` | 1 if a component of that class and name is present (2 arguments), otherwise 0 |

`SumChildrenIf`, `SumAcrossIf`, `MaxAcrossIf`, `MinAcrossIf`, `IfValidAnd`, `ListRevRefIf`, and `UniqueListRevRefIf` accept a comparison inside their arguments. See [Comparisons inside arguments](#comparisons-inside-arguments).

## Walking the model

These calls read a property on the current object, an ancestor, a child, or an object reached through a reference.

| Call | Behavior |
|------|----------|
| `Local( Prop [, index] )` | Property of the current object |
| `Parent( Prop )`, `Parent2`, `Parent3` | Property of the parent, grandparent, great-grandparent |
| `Global( Class:Prop [, index] )` | Property addressed from the project |
| `LocalRef( RefProp:Prop )`, `ParentRef`, `Parent2Ref`, `Parent3Ref`, `GlobalRef` | `Prop` on the object a reference points at: `LocalRef( Construction:FramingFactor )` |
| `ChildRef( Class:Prop, index )` | A child of that class by 1-based index: `ChildRef( FluidSeg:Name, MaxChild( FluidSeg:PriSupSegIdx ) )` |
| `ChildCount( Class )`, `ComponentCount( Class )` | Children of that class on the current object; all objects of that class |
| `ChildIndex`, `ComponentIndex` | Position of the current or named object |
| `ComponentType`, `ParentComponentType()`, `Parent2ComponentType`, `Parent3ComponentType` | Class name string. `ParentComp` is used as a bare name with the same meaning |
| `CompName` | Name of a class instance (2 arguments) |

## Aggregation

These calls reduce many objects to a sum, an extreme, or a list.

| Call | Behavior |
|------|----------|
| `SumChildren( Class:Prop )` | Sum over children. Often multiplied by a count: `SumChildren( Fan:FlowCap ) * Cnt` |
| `SumRevRef( Class:RefProp, Class:ValueProp )` | Rev is reverse reference. Sum `ValueProp` on objects of that class whose `RefProp` points at the current object: `SumRevRef( DwellUnit:WasherZoneRef, DwellUnit:HaveWasher )` (`T24NRMF/ResOtherZn-General.rule`) |
| `SumAll( Prop )` | Sum over all objects of that class |
| `SumChildrenIf`, `SumAcrossIf`, `SumRevRefEx` | Filtered and extended sums. Argument form of the `If` calls is in [Comparisons inside arguments](#comparisons-inside-arguments) |
| `MaxChild`, `MinChild`, `MaxAll`, `MinAll`, `MaxRevRef`, `MinRevRef` | Maximum or minimum over children, all objects, or referencing objects |
| `MaxAcrossIf`, `MinAcrossIf` | Conditional maximum or minimum. See [Comparisons inside arguments](#comparisons-inside-arguments) |
| `MaxChildComp`, `MinChildComp`, `MaxAllComp`, `MaxRevRefComp` | Return the object that holds the extreme, not the value |
| `ListRevRef`, `ListRevRefIf`, `UniqueListRevRef`, `UniqueListRevRefIf` | Lists of referencing objects. The `If` forms are in [Comparisons inside arguments](#comparisons-inside-arguments) |
| `NumUniqueChildVals` | Count of distinct child values |
| `CountRefs`, `CountNoRefs`, `CountUniqueParentRefs` | Reference counts |

## Comparisons inside arguments

A comparison is normally an expression operator ([Operators](expressions.md#operators)). The compiler accepts one inside a function argument only for these seven calls (`CurrentFunctionAllowsConditionalOperators` in `expFormula.c`): `SumChildrenIf`, `SumAcrossIf`, `MaxAcrossIf`, `MinAcrossIf`, `IfValidAnd`, `ListRevRefIf`, and `UniqueListRevRefIf`.

The filter is one comparison: `=`, `==`, `!=`, `<>`, `.NE.`, `<`, `>`, `<=`, or `>=`. The property on the left is on the object being summed, maximized, or listed. `.AND.` and `.OR.` stay in the expression around the call.

| Call | Form |
|------|------|
| `SumChildrenIf( Class:Prop, comparison )` | Sum that child property where the comparison is true. `SumChildrenIf( Door:Area, Door:Status > 1 )` (`T24SFam/Rules_BudgetConversion.rule`) |
| `SumAcrossIf( Class:Prop, comparison )` | The same sum over every object of that class. `SumAcrossIf( AirSys:ResHVACAutoSizing, AirSys:ServesResZn > 0 )` (`T24NRMF/Analysis-Control.rule`) |
| `MaxAcrossIf( Class:Prop, comparison )`, `MinAcrossIf` | Maximum or minimum of that property where the comparison is true. `MaxAcrossIf( ResOtherZn:Top, ResOtherZn:HotWtrUseDUEquiv > 0 )` (`shared/Rules_Default_ResDHW.rule`) |
| `ListRevRefIf( Class:RefProp, comparison, … )`, `UniqueListRevRefIf` | Names of objects whose `RefProp` points at the current object and whose comparison is true. Format strings and the name property follow the comparison. `UniqueListRevRefIf` drops duplicate names. `ListRevRefIf( AirSys:ProjRef, AirSys:NRCAMch02A = 1, "%s", ", %s", " and %s.", AirSys:Name )` (`T24NRMF/Project-ComplianceForms.rule`) |
| `IfValidAnd( comparison )` | 1 if the comparison is true, 0 if it is false or either side is undefined. `IfValidAnd( CommKitArea > 0 )`. When to wrap a comparison is in [if](expressions.md#if) |

## Enumerations

These calls turn an enumeration property into the symbol string the user sees, or into the integer stored for that symbol.

| Call | Behavior |
|------|----------|
| `EnumString( Prop )` | Symbol string of an enumeration property. Often passed into text-keyed table lookups |
| `EnumValue`, `SymValue` | Integer for a symbol |
| `LocalSymbolString`, `ParentSymbolString`, `Parent2SymbolString`, `Parent3SymbolString`, `GlobalSymbolString`, and their `…RefSymbolString` forms | Symbol string reached through that navigation |
| `LocalSymbolValue`, `ParentSymbolValue`, … `GlobalRefSymbolValue` | Integer reached the same way |
| `EnsureSymbolExists` | Make sure a symbol string is a legal selection |

## Messages

These calls write errors, warnings, and log lines. An error stops compliance; a warning does not.

| Call | Behavior |
|------|----------|
| `PostError( format, … )` | Compliance error; keeps analysis from completing. `printf`-style format |
| `PostWarning( format, … )` | Warning; analysis continues |
| `PostMessageToLog( format, … )` | Log line only. Current call sites are all commented out |
| `AppendMessage` | Add text to an existing message string |
| `LogDuration( format )` | Elapsed time since the previous call; used as the body of a debug property (`Battery.rule`) |
| `error` | Older expression-error helper (3 arguments). New rules use `PostError` |
| `MessageBox` | UI dialog. Do not rely on it in analysis that may run from the CLI |

## Creating and changing objects

These change the building model. Comp in these names means component: one object of a BEMBase class. Use them in rulelists (prep, CSE, budget, reports), not in place of `DEFAULT` on a simple calculated property.

| Call | Behavior |
|------|----------|
| `EvalRulelist( "Name" [, EvalOption [, "Obj:Prop"]] )` | Run a named rulelist. `EvalOption` is `0`, `1`, or `2`. See [Calling a list](rulelists.md#calling-a-list) |
| `EvalRulelistOnCSVColumns` | Evaluate a rulelist driven by CSV columns |
| `CreateComp( Class, "Name" [, "RuleList"] )` | Create a component and optionally evaluate a list on it. See the CF1R example in [Calling a list](rulelists.md#calling-a-list) |
| `CreateCompFor`, `AssignOrCreateComp` | Create a component, or reuse a matching component |
| `CreateChildren`, `DeleteChildren` | Add or remove children of the current object |
| `DeleteComp`, `DeleteAllComps` | Delete one component, or every component of a class |
| `CopyComp` | Copy a component |
| `ImportComponentFromFile` | Read a component from a file |
| `RuleLibrary( Class, "Name" … )` | Pull a library object into the model. See [Libraries](tables-and-libraries.md#libraries) |
| `OrderAssignments( "Class", "Class:Prop" )` | Reorder assignments: `OrderAssignments( "Tiers", "CPR_Tier:TierNumber" )` in `Rules_CUAC.rule` |
| `SetObjectFlagBySum` | Set a flag from a sum across objects (`HVACSecondary-TerminalUnit-FPBoxes.rule`) |
| `SetNextArrayElement`, `SumIntoArrayElement` | Write into an array element |
| `EnsureChildAssigned` | Require that a child reference is filled |

## Strings, numbers, and dates

These are general-purpose calls used inside expressions. Rule-specific behavior is in the groups above.

| Group | Names |
|-------|-------|
| Arithmetic | `abs`, `min`, `max` (2 arguments each), `int`, `round( x, digits )`, `mod`, `sqrt`, `pow`, `log`, `log10`, `exp`, `sin`, `asin`, `cos`, `acos`, `tan`, `atan` |
| Conversion | `ftoa`, `atof`, `FltToStr`, `StrToFlt`, `Format`, `FormatNL` |
| Strings | `strlen`, `substr( s, first, length )`, `strupper`, `strlower`, `find`, `findnocase`, `FindInString`, `ReplaceInString`, `CountOccurrences`, `SplitPath`, `EnsureStringUniqueness`, `UniqueComponentName`, `LocalMaxStringLength` |
| Dates | `CurrentTime`, `CurrentYear`, `Date`, `YrMoDaToSerial`, `SerialDateToYear`, `SerialDateToMonth`, `SerialDateToDayOfMonth`, `YrMoDaToDayOfWeek` |

`find( BatchDefsCSV, ":" ) >= 0` and `find( …, "/" ) == 0` in `BatchRuns.rule` show the result is a 0-based position. `YrMoDaToSerial(-1,-1,-1)` is "today" in the same file.

## Files, simulation input, and hourly results

These calls read or write files, emit simulation-engine text, and reduce hourly result arrays.

| Call | Role |
|------|------|
| `FileExists` | Test a path |
| `WriteToFile`, `OpenExportFile`, `WriteToExportFile`, `CloseExportFile`, `ExportFileConcat` | Text exports the rules own |
| `WriteToSimInput` | Emit a line of simulation-engine input (`Rules_PreSim.rule`) |
| `AddCSEReportCol` | Add a CSE report column |
| `RetrieveCSVValue` | Read one CSV cell (4 arguments) |
| `HourlyResultSum` | Sum an hourly result array |
| `ApplyHourlyResultMultipliers`, `…_NEM`, `…_Neg` | Scale hourly results by a factor table |
| `CopyHourlyResults` | Copy one hourly array onto another (6 arguments) |
| `ScheduleSum`, `SchDayHoursString` | Reduce a schedule to a total or a day-shape string |

## Geometry, envelope, and psychrometrics

`PolyLoopArea`, `ScalePolyLoop`, `InitializePolyLoop`, and `CreatePolyLoopChild` work on polygon geometry. `ConsAssmUFactor` and `ConsUFactorRes` return a construction U-factor. `DaylightableArea` returns the daylit area the lighting rules use. `Psych_HAProps` and `Psych_HAPropsValid` are psychrometric calculations; the `Valid` form is the guard.

## Report builders

`CreateSCSysRptObjects`, `CreateDHWRptObjects`, `CreateIAQRptObjects`, `CreateDwellUnitHVACSysObjects`, `CreateDwellUnitRptObjects`, and `CreateDwellUnitDHWHeaters` build the object trees behind compliance reports. Use them only where call sites already do; do not invent new factories.

## Highlighter gaps

The VS Code grammar `Utils/vsce/cbecc-rule-formatter/syntaxes/rule.tmLanguage.json` does not list `OrderAssignments` or `SetObjectFlagBySum`. Both are valid in the engine and used in current rules.

---

## Appendix: every registered name

From `functable[]` on the `master` branch of the 'CBECC core' repository. Commented-out historical entries (`RefIndex`, `SymIndex`) are omitted. `StoreBDBase` and `BDBaseDBID` are old names for `StoreBEMProc` and `BEMProcDBID`.

| Long name | Alias | Arguments |
|-----------|-------|-----------|
| `log` | — | 1 |
| `exp` | — | 1 |
| `pow` | — | 2 |
| `abs` | — | 1 |
| `strupper` | — | 1 |
| `strlower` | — | 1 |
| `min` | — | 2 |
| `max` | — | 2 |
| `int` | — | 1 |
| `log10` | — | 1 |
| `sin` | — | 1 |
| `asin` | — | 1 |
| `cos` | — | 1 |
| `acos` | — | 1 |
| `tan` | — | 1 |
| `atan` | — | 1 |
| `sqrt` | — | 1 |
| `ftoa` | — | 1 |
| `mod` | — | 2 |
| `strlen` | — | 1 |
| `find` | — | 2 |
| `findnocase` | — | 2 |
| `atof` | — | 1 |
| `round` | — | 2 |
| `substr` | — | 3 |
| `error` | `#E` | 3 |
| `SymValue` | `#SV` | 1 |
| `EnumValue` | `#SV` | 1 |
| `SumAll` | `#SA` | 1 |
| `ChildCount` | `#CC` | 1 |
| `RuleLibrary` | `#RL` | var |
| `ChildRef` | `#CR` | 2 |
| `Parent` | `#P` | var |
| `Parent2` | `#P2` | var |
| `Parent3` | `#P3` | var |
| `Local` | `#L` | var |
| `Global` | `#G` | var |
| `SumChildren` | `#SC` | var |
| `LocalRef` | `#LR` | var |
| `ParentRef` | `#PR` | var |
| `Parent2Ref` | `#PR2` | var |
| `Parent3Ref` | `#PR3` | var |
| `SumRevRef` | `#SR` | var |
| `MaxChild` | `#MC` | var |
| `MaxAll` | `#MA` | var |
| `MaxRevRef` | `#MR` | var |
| `CurrentTime` | `#CT` | 0 |
| `Date` | `#D` | 3 |
| `EnsureSymbolExists` | `#ESE` | 0 |
| `EvalRulelist` | `#ER` | var |
| `CreateChildren` | `#CCH` | var |
| `DeleteChildren` | `#DCH` | var |
| `CreateComp` | `#CCO` | var |
| `DeleteComp` | `#DCO` | var |
| `DeleteAllComps` | `#DAC` | var |
| `StoreBDBase` | — | 2 |
| `StoreBEMProc` | `#SB` | 2 |
| `LocalCompAssigned` | `#LCA` | var |
| `ParentCompAssigned` | `#PCA` | var |
| `LocalIsDefault` | `#LID` | var |
| `ParentIsDefault` | `#PID` | var |
| `CurrentYear` | `#CY` | 0 |
| `MinChild` | `#MIC` | var |
| `MinAll` | `#MIA` | var |
| `MinRevRef` | `#MIR` | var |
| `FltToStr` | `#F2S` | var |
| `LocalSymbolString` | `#LSS` | var |
| `ComponentIndex` | `#COI` | var |
| `ChildIndex` | `#CHI` | var |
| `Format` | `#FMT` | var |
| `LocalStatus` | `#LST` | var |
| `ParentStatus` | `#PST` | var |
| `PostError` | `#PE` | var |
| `PostWarning` | `#PW` | var |
| `CompExists` | `#CE` | 2 |
| `GlobalSymbolString` | `#GSS` | var |
| `GlobalStatus` | `#GST` | var |
| `CountRefs` | `#CRS` | var |
| `CompName` | `#CN` | 2 |
| `CountUniqueParentRefs` | `#CUPRS` | var |
| `CountNoRefs` | `#CNRS` | var |
| `MaxRevRefComp` | `#MRC` | var |
| `MaxAllComp` | `#MAC` | var |
| `ComponentCount` | `#CMPC` | 1 |
| `FirstBitwiseMatchComp` | `#FBMC` | var |
| `BitwiseMatchCount` | `#BMC` | var |
| `UniqueComponentName` | `#UCN` | var |
| `EnsureStringUniqueness` | `#ESU` | var |
| `FileExists` | `#FE` | 1 |
| `ImportComponentFromFile` | `#ICFF` | var |
| `EnsureChildAssigned` | `#ECA` | 0 |
| `SplitPath` | `#SP` | 2 |
| `MaxRevRefArray` | `#MRA` | var |
| `CountOccurrences` | `#CO` | 2 |
| `SumIntoArrayElement` | `#SIA` | 3 |
| `SumRevRefEx` | `#SRE` | var |
| `LocalSymbolInvalid` | `#LSI` | var |
| `MessageBox` | `#MBX` | var |
| `GlobalRef` | `#GR` | var |
| `BDBaseDBID` | — | 3 |
| `BEMProcDBID` | `#DBID` | 3 |
| `PostMessageToLog` | `#PM2L` | var |
| `FindInString` | `#FIS` | 2 |
| `ReplaceInString` | `#RIS` | 2 |
| `LocalMaxStringLength` | `#LMSL` | var |
| `ParentStringArrayElement` | `#PSAE` | 2 |
| `ParentComponentType` | `#PCT` | 0 |
| `LocalArrayIndex` | `#LAI` | 4 |
| `ComponentArray` | `#CA` | var |
| `GlobalCompAssigned` | `#GCA` | var |
| `HourlyResultSum` | `#HRS` | var |
| `ApplyHourlyResultMultipliers` | `#HRM` | var |
| `ComponentType` | `#CTP` | 1 |
| `SumAcrossIf` | `#SAI` | var |
| `SumChildrenIf` | `#SCI` | var |
| `PolyLoopArea` | `#PLA` | 0 |
| `ScalePolyLoop` | `#SPL` | var |
| `WriteToFile` | `#W2F` | var |
| `ConsAssmUFactor` | `#CAUF` | 1 |
| `DaylightableArea` | `#DA` | 1 |
| `LogDuration` | `#LD` | var |
| `InitializePolyLoop` | `#IPL` | 0 |
| `GlobalValid` | `#GV` | var |
| `LocalValid` | `#LV` | var |
| `ParentValid` | `#PV` | var |
| `Parent2Valid` | `#PV2` | var |
| `Parent3Valid` | `#PV3` | var |
| `IfValidAnd` | `#IVA` | var |
| `CreatePolyLoopChild` | `#CPL` | var |
| `ConsUFactorRes` | `#CUFR` | 1 |
| `CreateSCSysRptObjects` | `#CSCSO` | 0 |
| `AssignOrCreateComp` | `#ACC` | var |
| `CreateDHWRptObjects` | `#CDO` | 0 |
| `CreateIAQRptObjects` | `#CIO` | 0 |
| `ValidOr` | `#VO` | var |
| `LocalRefSymbolString` | `#LRSS` | var |
| `ParentSymbolString` | `#PSS` | var |
| `ParentRefSymbolString` | `#PRSS` | var |
| `Parent2SymbolString` | `#P2SS` | var |
| `Parent2RefSymbolString` | `#PR2SS` | var |
| `Parent3SymbolString` | `#P3SS` | var |
| `Parent3RefSymbolString` | `#PR3SS` | var |
| `EnumString` | `#ES` | 1 |
| `CreateDwellUnitHVACSysObjects` | `#CDHO` | 0 |
| `MaxChildComp` | `#MCC` | var |
| `MinChildComp` | `#MICC` | var |
| `YrMoDaToSerial` | `#YMD2S` | 3 |
| `SerialDateToDayOfMonth` | `#D2D` | 1 |
| `SerialDateToMonth` | `#D2M` | 1 |
| `SerialDateToYear` | `#D2Y` | 1 |
| `YrMoDaToDayOfWeek` | `#YMD2DW` | 3 |
| `CreateDwellUnitRptObjects` | `#CDURO` | 0 |
| `ListRevRef` | `#LRR` | var |
| `ListRevRefIf` | `#LRRI` | var |
| `OpenExportFile` | `#OXF` | var |
| `WriteToExportFile` | `#WXF` | var |
| `CloseExportFile` | `#CXF` | 1 |
| `StrToFlt` | `#S2F` | 1 |
| `CreateDwellUnitDHWHeaters` | `#CDUWH` | 0 |
| `AddCSEReportCol` | `#ACRC` | 2 |
| `ApplyHourlyResultMultipliers_NEM` | `#HRMN` | var |
| `ApplyHourlyResultMultipliers_Neg` | `#HRMNg` | var |
| `CopyHourlyResults` | `#CHR` | 6 |
| `GlobalRefSymbolString` | `#GRSS` | var |
| `ScheduleSum` | `#SS` | var |
| `UniqueListRevRef` | `#ULRR` | var |
| `UniqueListRevRefIf` | `#ULRRI` | var |
| `Parent2ComponentType` | `#P2CT` | 0 |
| `Parent3ComponentType` | `#P3CT` | 0 |
| `SchDayHoursString` | `#SDHS` | var |
| `WriteToSimInput` | `#WSI` | var |
| `RetrieveCSVValue` | `#RCSVV` | 4 |
| `EvalRulelistOnCSVColumns` | `#ERCC` | var |
| `AppendMessage` | `#AM` | var |
| `GlobalSymbolValue` | `#GSV` | var |
| `GlobalRefSymbolValue` | `#GRSV` | var |
| `LocalSymbolValue` | `#LSV` | var |
| `LocalRefSymbolValue` | `#LRSV` | var |
| `ParentSymbolValue` | `#PSV` | var |
| `ParentRefSymbolValue` | `#PRSV` | var |
| `Parent2SymbolValue` | `#P2SV` | var |
| `Parent2RefSymbolValue` | `#PR2SV` | var |
| `Parent3SymbolValue` | `#P3SV` | var |
| `Parent3RefSymbolValue` | `#PR3SV` | var |
| `FormatNL` | `#FMTNL` | var |
| `Psych_HAPropsValid` | `#PSHAPV` | var |
| `Psych_HAProps` | `#PSHAP` | var |
| `NumUniqueChildVals` | `#NUCV` | var |
| `CreateCompFor` | `#CCF` | var |
| `ExportFileConcat` | `#XFC` | var |
| `SetNextArrayElement` | `#SNAE` | 1 |
| `MaxAcrossIf` | `#MXAI` | var |
| `MinAcrossIf` | `#MNAI` | var |
| `CopyComp` | `#CPC` | var |
| `OrderAssignments` | `#OA` | 2 |
| `SetObjectFlagBySum` | `#SOFS` | var |
