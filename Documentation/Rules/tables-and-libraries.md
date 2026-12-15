# Tables and libraries

Rules read two kinds of reference data: lookup tables compiled into the ruleset, and library objects a rule can pull into the model by name.

## Inline tables

An inline table sits in a `.rule` file between `TABLE` and `ENDTABLE`. From `OpaqueEnvelope-UndergroundFloors.rule`:

```
TABLE HeatedSlabFFactor
    SlabInsOrientation    HtdOrUnhtd  FFactor FFactor FFactor ...
    SlabInsThrmlR=                    R0      R5      R7_5    ...
    None                  HeatedSlab  1.350   NA      NA      ...
    12inHorizontal        HeatedSlab  1.350   1.310   1.310   ...
    ...
ENDTABLE
```

The first row names the key columns and the return columns. The `SlabInsThrmlR=` row labels the repeated return column, so one return name (`FFactor`) depends on a third key. `NA` marks a combination the table does not define.

The call names the table, the return column, and each key ([Expressions](expressions.md#function-and-table-calls)):

```
HeatedSlabFFactor:FFactor( "SlabInsOrientation", ap:SlabInsOrientation,
                           "HeatedOrUnheated",   ap:HeatedOrUnheated,
                           "SlabInsThrmlR",      ap:SlabInsThrmlR )
```

A cell can hold a message token instead of a number. [Syntax Examples/Table Lookup Syntax.rule](Syntax%20Examples/Table%20Lookup%20Syntax.rule) has a cell `Warning1`, and a footer row gives that warning's text. The lookup returns the string, so the calling expression has to handle it.

## CSV tables

Most code tables are CSV files under `RulesetSrc/T24NRMF/Tables`, `RulesetSrc/T24SFam/Tables`, and `RulesetSrc/shared/Tables`. A year in a table file name is the code cycle the table belongs to.

### NRMF: `TABLEFILES`

`TABLEFILES` lists paths. The CSV starts with a `TABLE Name` row, then the column-name row, then data. `App5-4A_SpaceBySpace-T24N_2025.csv` defines `TABLE SpaceFunctionData`; its key column is `FuncType`, and the other columns (`VentSpcFuncDef`, `OccDens`, …) are what rules ask for:

```
SpaceFunctionData:VentSpcFuncDef( "FuncType", EnumString( SpcFunc ) )
```

### SFam: `TABLELIST`

`TABLELIST` names the table in the manifest and points at the file, with two integers:

```
T24RSlabEdgeInsulationTable( "Tables\T24RSlabEdgeInsulation.csv", 1, 10 )
```

The first integer is the number of search columns. The second is the number of data columns after them that can be returned. `0, 0` means the newer named-column format, the same one the CSV `TABLE` header uses: `T24RHeatingEquipmentTable( "Tables\T24RHeatingEquipment.csv", 0, 0 )`. Section 2 of the `Rules-2025.txt` header is the full description. The NRMF manifest also has a `TABLELIST` block in this form.

### Subsets

A `RULESUBSET` groups lookup tables so the compiler can store one hash for the group. Rules still look those tables up the same way. The group is how analysis can tell whether the files on disk are the ones this ruleset was compiled with. From `T24N_2025.txt`:

```
RULESUBSET "25NRMF_HourlyMultTables"
  TABLE "Tables\2025NR_SLCCbyCZandFuel.csv"
  TABLELIST
    HrlyNEMLSCTable( "Tables\T24 2025 NEM3-LSC Factors by CZ.csv", 1, 16 )
  END
ENDRULESUBSET
```

| Ruleset | 2025 subsets |
|---------|--------------|
| NRMF | `25NRMF_HourlyMultTables`, `25_CUACTables`, `RuleSubsetFileHashes` |
| SFam | `25SFam_HourlyMultTables`, `SFam25_CUACTables`, `SFamRuleSubsetFileHashes` |

`25NRMF_HourlyMultTables` and `25SFam_HourlyMultTables` hold the hourly compliance-factor tables. `25_CUACTables` and `SFam25_CUACTables` hold the utility-rate tables. A swapped file in either pack changes the compliance result. The compiler writes the stored hashes into `RuleSubsetFileHashes.csv`. The last subset, `RuleSubsetFileHashes` or `SFamRuleSubsetFileHashes`, holds that stored table.

During analysis, Compliance Manager calls `CheckSubsetFileHashes` in `shared/Rules_SubsetFileHashes.rule`. The list compares `Proj:FileHashToCheck` with the stored hash and sets `Proj:FileHashStatus`: `0` match, `1` missing input, `2` hash too short, `3` mismatch. That call is one of the named rulelists in [How rules run](how-rules-run.md). When you add a CSV to a subset, add it to the subset block and recompile so the hash CSV is rewritten.

`CAComFileHashes_2025.csv` and `CAResFileHashes25.csv` are separate ruleset file-hash tables in the normal table list. No page describes when they are checked. OptionsCSV `BypassValidFileChecks` skips valid-file and hash checks; see [OptionsCSV](../CLI/options-csv.md).

### Where table data comes from

Many CSVs are generated from workbooks under `Documentation/T24N/` and `Documentation/T24Res/`, and from `T24SFam/To-Docu/*.xlsx`. Edit the workbook, export the CSV into `RulesetSrc`, then recompile.

## Libraries

A library file is a catalog of named building objects (materials, systems, schedules). It is not a software library, and it is not a rule file. NRMF lists library files under `LIBRARYFILES` (2025: `Library_BaseConstructions-T24N.rule`, `Library_Schedules-T24N.rule`, `Library_Plant-T24N.rule`, `Library_HVAC-T24N.rule`, `Library_PerformanceCurves-T24N.rule`). SFam uses `LIBRARY` lines (`Library.txt`, `Library_Schedules-T24N.rule`).

An object is a class name, a quoted name, then `Property = value` pairs, ended by `..`. From `Library_HVAC-T24N.rule`:

```
ZnSys   "BaseZnSys1"
  Type = "SZAC"
  UnitaryCat = "AC"
  SubType = "Split1Phase"
  BaseSysNum = 1
  CoilClgRef = "BaseSys1 CoilClg"
  CoilHtgRef = "BaseSys1 CoilHtg"
  FanRef = "BaseSys1 SupFan"
  ..
```

A reference inside the library is the quoted name of another library object. `Library.txt` in SFam writes one object per line in the same form (`Mat  "Gypsum Board"  Thickness = 0.5  …  ..`).

Rules pull a library object in with `RuleLibrary( Class, "Name" )`, for example `RuleLibrary( Cons, "Asphalt Shingle Roof" )` in `GenerateModel.rule`. `ImportComponentFromFile`, `CopyComp`, and `AssignOrCreateComp` are the other ways to bring objects in ([Functions](functions.md#creating-and-changing-objects)).
