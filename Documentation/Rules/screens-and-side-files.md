# Screens and side files

The rules compute values. A set of companion text files describes how those values are shown, which values are legal, and which edits clear dependent inputs. Each file documents its own format in a header comment. This page is the map; the header is the specification.

## Screens

Screen files lay out the Windows dialogs. Each ruleset has its own, because the single-family screens came from CBECC-Res and the nonresidential screens from CBECC-Com.

| File | Ruleset |
|------|---------|
| `T24NRMF/T24N_YYYY Screens.txt` (2022, 2025, 2028) | Nonresidential and multifamily |
| `T24SFam/CAR25 Screens.txt`, `CAR22 Screens.txt` | Single family |
| `shared/Screens_Res.txt`, `Screens_Res-2022.txt`, `Screens_Res_2025.txt` | Residential screens for multifamily objects in the NRMF ruleset |

The manifest's `SCREENSFILE` names the deployed nonresidential screens file: `T24_2025/T24_2025 Screens.txt`, `T24_2028/T24_2028 Screens.txt`, or `T24N_2022/T24N_2022 Screens.txt`. After a compile, each screen file lives in two places: the source under `RulesetSrc/` and the copy the UI reads under `CBECC/Data/Rulesets/` ([Compile](compile.md#deployed-files)). Screens are not inside the ruleset `.bin`. Multifamily residential tabs are a second deployed file: `Screens_Res_2025.txt` in the 2025 and 2028 ruleset folders, and `Screens_Res.txt` in `T24N_2022/` (copied from `shared/Screens_Res-2022.txt`). For a quick test, edit that `Data/` copy and reopen the project. Copy the change back to `RulesetSrc/` before the next batch, which overwrites `Data/`. A lasting change needs that copy step, not a full recompile. The header of `T24N_2025 Screens.txt` is the format reference. The file is a sequence of comma-separated records, not rules. The numbers below are field positions on one record, in the order that header lists them. Each page in the screens file repeats a column banner above its controls.

A `TAB` record opens a dialog tab or wizard page. The Space Ventilation tab is five fields:

```
TAB, "Spc",  402,  15,  "  Ventilation  "
```

| Field | This record | Meaning |
|------:|-------------|--------|
| 1 | `TAB` | Start a new tab or wizard page |
| 2 | `"Spc"` | The BEMBase class whose properties the page edits |
| 3 | `402` | A unique integer page ID, also the help topic ID. Screen-specific help IDs are 100,000 + page ID |
| 4 | `15` | A module mask, a bitwise OR: 1 Project, 2 Architecture, 4 Lighting, 8 Mechanical, 15 all. Unused for wizards |
| 5 | `"  Ventilation  "` | The caption |

A `CTRL` record is one control on that page. The header numbers 23 fields. The list below keeps that order and groups the fields that travel together. This is the "Currently Active Space" combo on the same tab, with the spacing collapsed:

```
CTRL, "Active", 3000, TDCT_Combo, 250, 10, 580, 250, 25, FNT_STD, "Currently Active Space:", TA_RIGHT, -8, 4, 0, TA_LEFT, 0, 0, None, None, 0, 0, "The name of the currently selected space"
```

| Fields | This record | Meaning |
|-------:|-------------|--------|
| 1 | `CTRL` | One control |
| 2 | `"Active"` | The property name, which must belong to the page's class. A label or line that edits nothing uses `""` |
| 3 | `3000` | A control ID, unique on the page except for static labels |
| 4 | `TDCT_Combo` | The control type |
| 5–8 | `250, 10, 580, 250` | X, Y, height, and width, in pixels. For a line, height and width are the end point |
| 9 | `25` | A type-specific value (character limit, decimal places, radio-button integer, list mode, …) |
| 10–23 | `FNT_STD` through the quoted message | Font, label, justification (`TA_RIGHT`), label offset (`-8, 4`), units-label fields, editable and display conditions (`None`), erase offsets, and the status-bar message |

Control types the header marks as implemented:

| Type | Edits |
|------|-------|
| `TDCT_Edit` | A string, integer, or float. Can display a symbol or an object but not edit one |
| `TDCT_Combo` | A symbol or an object reference |
| `TDCT_Button` | A push button. The value selects the command (open a referenced object's dialog, edit a polyloop, browse for a file) |
| `TDCT_Check` | An integer used as 0 or 1 |
| `TDCT_RadioG`, `TDCT_Radio` | An integer. `RadioG` starts the group |
| `TDCT_Label` | Static text, optionally followed by a property value |
| `TDCT_Line` | A line |
| `TDCT_List` | The list of objects of a class: all of them, or only children of the active parent |

The header also lists types marked `NYI` (not yet implemented): `TDCT_WMF`, `TDCT_Date`, `TDCT_ChkLst`, `TDCT_RTF`, `TDCT_HlpBtn`, `TDCT_IcnBtn`. Do not use them.

The header recommends control positions no larger than X 585 and Y 285, and source lines no longer than 300 characters. Its property-type names (`BDP_Int`, `BDP_Flt`, `BDP_Str`, `BDP_Sym`, `BDP_Obj`) are the BEMBase `BEMP_*` types.

## ToolTips and RTF help

ToolTips files attach a help string to a control: `T24NRMF/T24N ToolTips.txt`, and `T24SFam/T24R ToolTips.txt` (`T24R_2022 ToolTips.txt` for 2022). The manifest's `TOOLTIPSFILE` names the deployed copy.

An RTF (Rich Text Format) file is a formatted help topic. Files under `T24NRMF/RTF/`, `T24SFam/RTF/`, and `shared/RTF/` are referenced from screens. The compile batch copies them into the deployed ruleset folder.

`shared/RTF/Ht_E.rtf` is the electric-heating topic. Its text is:

> Electric: All electric heating systems other than space conditioning heat pumps. Included are electric resistance heaters, electric boilers and storage water heat pumps (air-water) (StoHP). Distribution system can be Radiant, Baseboard or any of the ducted systems. [Efficiency Metric: HSPF]

## Single-family side files

`Rules-2025.txt` names six side files:

```
DATATYPES          "DataType.txt"
RANGES             "Ranges.txt"
SYMBOLS            "Symbols.txt"
MAXCHILD           "MaxChild.txt"
RESETS             "Resets.txt"
UNIQUEASSIGNMENTS  "UniqueAssignments.txt"
```

The NRMF ruleset carries the same information inside each `RULE` (`INPUTCLASS`, `MINIMUM` / `MAXIMUM`, `OPTION`, `RESETS`) and in BEMBase.

### Datatype.txt

The file on disk is `Datatype.txt`; the manifest spells it `"DataType.txt"`, which works because Windows paths are case-insensitive. 2022 uses `Datatype-22.txt`. One row per property:

```
;component:param([idx]),   data type,  pv,   ue, udd,   di, dp, rud
DEFAULT,                  Prescribed,   0,    1,   1,    1,  1,  1
```

| Column | Meaning, from the header |
|--------|--------------------------|
| data type | The input class: `Compulsory`, `Required`, `CondRequired`, `Optional`, `Default`, `CriticalDef` (not supported), `Prescribed`, `NotInput` |
| `pv` | Primary variable. The user defines primary variables first when an object is created; then the full object dialog appears |
| `ue` | User editable |
| `udd` | A user-defined default is allowed |
| `di`, `dp` | Display input / display proposed. Unused for residential |
| `rud` | Re-classify as user-defined. `1` rewrites rule-defaulted data as user input on each File-Save, which turns off later defaulting for that property |

The header's format line names the eighth column "display budget", but its field descriptions and the column heading treat it as `rud`.

The class meanings match [INPUTCLASS](rules.md#inputclass), with one difference: here `Required` and `CondRequired` "may be defaulted by the ruleset", and the user must supply a value only if the rules do not.

The `DEFAULT` row sets every property the file does not list, and it must come first. `[ALL]` applies a row to every array element. Rows apply in file order, so `Space:Area[ALL]` followed by `Space:Area[1]` sets all elements and then overrides the first.

### Ranges.txt

`Ranges.txt` is the single-family range check. One row rejects or warns on a property value.

```
Class:Property[index]  operator  limit,  condition,  ERROR|WARNING|MESSAGE,  "text"
```

`operator` is `=`, `<=`, `>=`, `<`, or `>`. `limit` is a number or another property. `condition` is `None` or an expression that must be true before the check runs.

`ERROR`, `WARNING`, and `MESSAGE` are all shown to the user and written to the project log. `ERROR` and `WARNING` also go to the compliance results. An `ERROR` prevents compliance processing from completing. Checks run in file order, so write `ERROR` rows before `WARNING` rows.

### Symbols.txt

Conditional enumeration lists, in the record layout of the BEMEnums files ([Enumerations](bembase.md#enumerations)): a `0` record names the property and default, optional `1` records give the condition, and `2` records list the choices. Several `0` records in a row share the list that follows.

### Resets.txt

When the user edits one property, others are cleared and defaulted again.

| Record | Contents |
|-------:|----------|
| `0` | The property the user edits |
| `1` | A property to reinitialize |

Several `0` records in a row share the `1` records that follow. Rulelist flag 4 suppresses these resets while that list runs ([The four flags](rulelists.md#the-four-flags)).

### MaxChild.txt

A `Class, maximum` list capping how many children of a class an object may have. Every entry in the current SFam file is commented out.

### UniqueAssignments.txt

Names component classes whose assignments must be unique while `Proj:UniqueAssignFlag` equals a given integer. The header maps the integers to stages: `0` ProposedInput, `1` PostProposedInput, `2` BudgetConversion. It also says to set `Proj:RemoveDupsFlag` to that integer at the end of the rulelist, so duplicate user-defined components are deleted before simulation.

### Libraries

Library files are named by `LIBRARY` lines in the manifest, separate from the six side-file keywords above. See [Libraries](tables-and-libraries.md#libraries).

## Editor support

[`Utils/vsce/cbecc-rule-formatter`](../../Utils/vsce/cbecc-rule-formatter/) is a VS Code grammar for `.rule` files. It highlights comments, `if` / `switch`, `RULE` / `ENDRULE`, clause keywords, `INPUTCLASS` and `DATATYPE` values, built-in function names, and `UNDEFINED` / `UNCHANGED`. It is a highlighter, not a compiler; it is missing two functions ([Highlighter gaps](functions.md#highlighter-gaps)).
