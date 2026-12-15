# Expressions

An expression is a formula that evaluates to one value: a number, a string, an enumeration, or a reserved result (`UNDEFINED`, `UNCHANGED`, `NONE`). It is the text under a property-rule clause and the text inside the braces of a rulelist assignment. The language in both places is the same.

```
DEFAULT
  "Detailed"

Proj:EnergyCodeYearNum = { 2025 }
```

`"Detailed"` and `2025` are the expressions. `DEFAULT`, the left-hand side, and the braces are packaging. An `if` … `endif` or `switch` … `endswitch` is an expression too: each branch produces a value, and the whole construct is that one value.

There are no statement blocks, no loops, and no assignment inside an expression. Repetition over objects is done by built-in functions (`SumChildren`, `MaxChild`, …; see [Functions](functions.md)).

The parser is `src/BEMProc/expFormula.c` in the 'CBECC core' repository ([CBECC-software/cbecc](https://github.com/CBECC-software/cbecc)). The 2011 FRS §5 description is historical; this page is written against current `RulesetSrc`.

## Packaging

The expression text is the same in both rule styles. What differs is how the file wraps it.

| Style | Form |
|-------|------|
| Property rule | Bare expression under a clause keyword. `DEFAULT` then `if( IfValidAnd( CommKitArea > 0 ) ) then ValidOr( VentFlow, 0 ) else 0 endif` (`Building-AirBalance.rule`) |
| Rulelist | `Class:Prop = { expression }`, braces required |

## Comments, case, and layout

Comments, case, and layout work the same way in a property rule and in a rulelist.

- `//` and `;` both comment to the end of the line, and both appear inside rule bodies. In templates, `//` comments are permanent and `;` comments are instructions to delete. Some property-rule keywords read comment lines as part of their value; see [Rules](rules.md#file-conventions).
- Keywords and function names are case-insensitive. Current rules contain `if` and `IF`, `LocalStatus` and `Localstatus`, `IfValidAnd` and `IfValidANd`. New NRMF rules use lowercase `if` / `then` / `else` / `endif`.
- Indentation is not significant.
- A string literal can span lines inside one pair of quotes. That is how long `PostError` messages are wrapped.

## Literals

A literal is a value written directly in the expression.

| Kind | Written as | Notes |
|------|------------|-------|
| Integer | `0`, `2025` | No boolean type. `0` is false; non-zero is true, so `if( Parent( IsNew ) )` works |
| Float | `0.5`, `1.350` | |
| String | `"Detailed"` | Double quotes. `+` joins strings (`DefaultProjPath + BatchDefsCSV` in `BatchRuns.rule`) |
| Enumeration | `"SZAC"` or the symbol's integer | Rules compare against either. `EnumString( Prop )` returns the string; `EnumValue` / `SymValue` return the integer |

### Reserved values

These are assignment results, not strings or numbers:

| Word | Effect |
|------|--------|
| `UNDEFINED` | Clear the property. Its data status becomes 4 (`BEMS_RuleDefined`) |
| `UNCHANGED` | Leave the stored value alone |
| `NONE` | A reference property points at no object |

The usual pattern is to write the property only when a condition holds, and return `UNCHANGED` otherwise.

## Operators

Operators combine values inside an expression. Function calls for other math are listed in [Functions](functions.md).

| Kind | Operators | Example | Notes |
|------|-----------|---------|-------|
| Arithmetic | `+` `-` `*` `/` | `MatRef[1]:Dens * MatRef[1]:Thkns / 12` (`ConstructAssembly.rule`) | Other arithmetic is in [Functions](functions.md): `abs`, `min`, `max` (2 arguments each), `int`, `round( x, digits )`, `mod`, `sqrt`, `pow( x, x )`, `log`, `log10`, `exp`, `sin`, `asin`, `cos`, `acos`, `tan`, `atan` |
| Comparison | `<` `>` `<=` `>=` | `SpcFunc < 200` (`T24SFam/Rules_Default_OtherZone.rule`) | |
| Equality | `=` `==` | `FenConsRef:FenType = "Skylight"` (`Fenestration-General.rule`); `mod( HPWHModel, 100 ) == 99` (`shared/Rules_Default_ResDHW.rule`) | NRMF property rules mostly use `=`. `==` appears in rulelists |
| Inequality | `!=` `<>` `.NE.` | `Type != "ServiceHotWater"` (`Analysis-Control.rule`); `Proj:CliZnNum <> 7` (`HVACPrimary-Boilers.rule`); `HeaterElementType .NE. 5` (`shared/Rules_Default_ResDHW.rule`) | |
| Logical | `.AND.` `.OR.` | `LocalStatus( SoftwareVersionDetail ) < 1 .AND. LocalStatus( SoftwareVersion ) > 0` (`T24SFam/CF1RPRF01E_Master.rule`) | Group mixed conditions with parentheses |

`.AND.` and `.OR.` evaluate both sides. They do not short-circuit like C or Python `&&` / `||`. Guard each side that may be undefined with `IfValidAnd`.

The comparison, equality, and inequality tokens above are also legal as one argument of `SumChildrenIf`, `SumAcrossIf`, `MaxAcrossIf`, `MinAcrossIf`, `IfValidAnd`, `ListRevRefIf`, and `UniqueListRevRefIf`. See [Comparisons inside arguments](functions.md#comparisons-inside-arguments).

`&&`, `||`, and `$name` in rule files are CSE expression text inside quoted strings, not rule operators.

## if

`if` is an expression. Every `if` has `then`, `else`, and `endif`. A chain is `else if` … `endif endif`, one `endif` per `if`. From `TrmlUnit:InductionRat` in `HVACSecondary-TerminalUnit-FPBoxes.rule`:

```
if( Type = "ParallelFanBox" )
then  0.5
else if( IfValidAnd( IsActiveBeam > 0 ) .AND.
         IfValidAnd ( PriAirFlowMax > 0 ) )
then  SumChildren( CoilClg:ChBeamInducedFlow ) / PriAirFlowMax
else  UNDEFINED
endif endif
```

Wrap a comparison in `IfValidAnd( … )` whenever a property in it might have no value; a bare comparison against an undefined property is not safe. `ValidOr( value, fallback )` returns `fallback` when `value` is undefined.

## switch

`switch` is also an expression. From `HVAC-NRCCPRF.rule`:

```
switch (noXMLoutput_AirSysRef:SubType)
    case "Packaged3Phase" : "SinglePackaged3Phase"
    case "Packaged1Phase" : "SinglePackaged1Phase"
    case "Split3Phase"    : "Split3Phase"
    ...
    default :  UNDEFINED
endswitch
```

The switched value can be a string or an integer (`switch (SpcFunc)` against `case 242` in [Rulelists](rulelists.md#shape)). `case` labels are literal values, not expressions. Most rules use `if` chains; `switch` is used for long value maps like the one above.

## Property paths

A bare name (`VentFlow`) is a property of the current object: the object the rule is evaluating, or the left-hand-side object in a rulelist assignment.

| Written | Refers to |
|---------|-----------|
| `Type`, `Name`, `PriAirFlowMax` | The current object |
| `TrmlUnit:PriAirFlowMax` | That property on the ancestor (or the object itself) of class `TrmlUnit` |
| `AirSys:AirSeg:Fan:FlowEff` | As a `RULE` header, selects the parent chain the rule applies to |
| `Proj:ClimateZone` | The project object, from anywhere |
| `PriAirCondgSysRef[1]` | Element 1 of an array property. Indexes are 1-based |
| `PriAirCondgSysRef[1]:ExhFanPwrRat` | A property of the object that array element references (`HVACSecondary-Fan-Exhaust-T24N.rule`) |
| `ExhSysRef:Name` | A property of the object a reference property points at |
| `u:FanHtCoeff`, `ap:SlabInsOrientation` | The same property on another model copy. NRMF only; prefixes are in [Transforms](how-rules-run.md#transforms) |
| `Local( Prop )` | The current object's property, written explicitly. Extra arguments select an array element |
| `Parent( IsNew )`, `Parent2( … )`, `Parent3( … )` | Parent, grandparent, great-grandparent |
| `Global( Proj:ClimateZone )` | A property addressed from the project root, not necessarily an ancestor |
| `LocalRef( Construction:FramingFactor )` | Read through a reference property: `FramingFactor` on the object `Construction` points at (`Rules_BudgetConversion.rule`) |
| `ChildRef( FluidSeg:Name, index )` | A child of the given class by 1-based index (`HVACPrimary-General.rule`) |
| `ParentComp` | The parent's class name, compared as a string (`ParentComp = "AirSys"` in `Analysis-Control.rule`) |

`Local`, `Parent`, `Parent2`, `Parent3`, and `Global` each have siblings (`LocalRef`, `ParentStatus`, `ParentSymbolString`, …) listed in [Functions](functions.md).

SFam has no transforms. Proposed versus standard is done with separate rulelists, not with `u:` / `ab:` paths.

## Data status

Each stored property has a status number. The status says where the value came from. Read it with `LocalStatus( Prop )`, `ParentStatus( Prop )`, or `GlobalStatus( Prop )`. The enum is `BEM_PropertyStatus` in `src/BEMProc/BEMProc.h` in the 'CBECC core' repository.

### Status numbers

| Number | Name | Meaning |
|-------:|------|---------|
| 0 | `BEMS_Undefined` | No value |
| 1 | `BEMS_ProgDefault` | Program default |
| 2 | `BEMS_RuleDefault` | Rule default |
| 3 | `BEMS_RuleLibrary` | From a rule library object |
| 4 | `BEMS_RuleDefined` | Set by rules (not a default) |
| 5 | `BEMS_UserDefault` | User default |
| 6 | `BEMS_UserLibrary` | From a user library object |
| 7 | `BEMS_UserDefined` | User entered this value |
| 8 | `BEMS_SimResult` | Simulation result |

Statuses 0–4 are the rule side. Statuses 5–8 are the user side or a simulation result.

### Tests rules use

Rules compare the status to answer a question:

| Test | Question it answers |
|------|---------------------|
| `LocalStatus( Prop ) = 0` or `< 1` | Is there no value? |
| `LocalStatus( Prop ) > 0` | Is any value stored? |
| `LocalStatus( Prop ) < 5` | Is the value still on the rule side (0–4)? |
| `LocalStatus( Prop ) > 4` | Is the value on the user side or a sim result (5–8)? |
| `LocalStatus( Prop ) = 7` or `== 7` | Did the user enter this value? |

Use `= 7` when the rule must know the user entered the value. `> 4` is broader: it also matches user defaults, user library values, and sim results. Example: `ParentStatus( Status ) = 7` in `Fenestration-General.rule`.

A default that must not overwrite an existing value, from `Project-General.rule`:

```
if (LocalStatus( IsBatchProcessing ) > 0) then  UNCHANGED
else  0  endif
```

Use `LocalCompAssigned( RefProp )` to test whether a reference points at an object. A reference can be user-defined as `- none -` and still have a status. `Water-NRCCPRF.rule` explains why that case uses `LocalCompAssigned` instead of `LocalStatus`. `LocalIsDefault` / `ParentIsDefault` report whether the value came from a default.

## Function and table calls

A function call is `Name( arg, arg )`. Arguments are expressions, strings, or property paths.

A table lookup is written like a property path on the table: table name, return column, then alternating key-column names and values:

```
SpaceFunctionData:VentSpcFuncDef( "FuncType", EnumString( SpcFunc ) )

HeatedSlabFFactor:FFactor( "SlabInsOrientation", ap:SlabInsOrientation,
                           "HeatedOrUnheated",   ap:HeatedOrUnheated,
                           "SlabInsThrmlR",      ap:SlabInsThrmlR )
```

Table layout and registration are in [Tables and libraries](tables-and-libraries.md). A lookup can return a message token such as `Warning1` instead of a number; handle that string in the expression.

`Format` is `printf` style: a format string, then one argument per placeholder. From `Ruleset-Version-2025.rule`:

```
Format( "BEMCmpMgr 2025.3.0.1 (%g)", RuleRepoRev )
```

`PostError` and `PostWarning` take the same shape. The format string can break across lines inside the quotes.
