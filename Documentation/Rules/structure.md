# Ruleset structure

This page covers how [`RulesetSrc/`](../../RulesetSrc/) is laid out, how a year manifest assembles one ruleset, and how files are named. Compiling and deploying are in [Compile](compile.md). Shared terms are also in [Terms](README.md#terms).

## Terms used on this page


| *Term*            | *Meaning*                                                                                                             |
| ----------------- | --------------------------------------------------------------------------------------------------------------------- |
| **Schema root**   | A starter BEMBase file. NRMF uses `BEMBase.txt`. SFam uses `BEMBase-SFam.txt`. Each can include files from `shared/`. |
| **Source folder** | One of `T24NRMF/`, `T24SFam/`, or `shared/` under `RulesetSrc/`.                                                      |
| **Year manifest** | The file list for one code year. These files sit in the NRMF and SFam folders.                                        |
| **NRMF**          | Nonresidential and multifamily. Source folder: `T24NRMF/`.                                                            |
| **SFam**          | Single family. Source folder: `T24SFam/`.                                                                             |
| **BEMBase**       | The schema source files, and the compiled schema `.bin` that the manifest names.                                      |




## Top-level layout

`RulesetSrc` has two schema roots and three source folders. The year manifests are in the NRMF and SFam folders.

```
RulesetSrc/
  BEMBase.txt              NRMF data model (classes and properties); includes shared/ fragments
  BEMBase-SFam.txt         SFam data model
  T24NRMF/                 Nonresidential and multifamily (property rules)
  T24SFam/                 Single family (rulelists)
  shared/                  Fragments both compile in: BEMBase and enum pieces, tables, RTF, rulelist files
```

Older SVN paths and some CLI comments say `RulesetDev/Rulesets/`. In this repository everything lives under `RulesetSrc/`.


| Folder     | Manifests                                                                  | BEMBase                                  | Enums                                       | Screens                                                           | ToolTips                                      |
| ---------- | -------------------------------------------------------------------------- | ---------------------------------------- | ------------------------------------------- | ----------------------------------------------------------------- | --------------------------------------------- |
| `T24NRMF/` | `T24N_2019.txt`, `T24N_2022.txt`, `T24N_2025.txt`, `T24N_2028.txt`         | `RulesetSrc/BEMBase.txt`                 | `T24N_YYYY BEMEnums.txt` (2022, 2025, 2028) | `T24N_YYYY Screens.txt` (2022, 2025, 2028)                        | `T24N ToolTips.txt`                           |
| `T24SFam/` | `Rules-2022.txt`, `Rules-2025.txt`, `Rules-2025-x86.txt`, `Rules-2028.txt` | `RulesetSrc/BEMBase-SFam.txt`            | `CAR22 BEMEnums.txt`, `CAR25 BEMEnums.txt`  | `CAR22 Screens.txt`, `CAR25 Screens.txt`                          | `T24R ToolTips.txt`, `T24R_2022 ToolTips.txt` |
| `shared/`  | none; found through the compiler's shared path                             | `BEMBase_CSE *.txt`, `BEMBase_Res *.txt` | `BEMEnums_CSE.txt`, `BEMEnums_Res *.txt`    | `Screens_Res.txt`, `Screens_Res-2022.txt`, `Screens_Res_2025.txt` | —                                             |


`CAR` stands for CA Residential. Year-specific ACM values in NRMF often live in `Ruleset-Version-YYYY.rule` and in year-suffixed table names.

## Year manifests

The compiler starts at one manifest. Every other file is reached from it. A leading `;` or `//` on a line in any list comments that file out, which is how a year drops a file without deleting it.

### NRMF (`T24N_2025.txt`)

The 2025 nonresidential manifest is the pattern for the other NRMF years. It opens with a `RULESET` block, then lists every file that year compiles.

```text
FORMATVERSION   7

RULESET
   NAME "CA 2025 Nonresidential"
   LABELS  T24N_2025  T24N
   FULLNAME "CA 2025 Nonresidential, Vers. 1.0"
   FORMAT  DataModel
   BEMBASEFILE   "T24_2025\T24_2025 BEMBase.bin"
   SCREENSFILE   "T24_2025\T24_2025 Screens.txt"
   TOOLTIPSFILE  "T24_2025\T24_2025 ToolTips.txt"
ENDRULESET
```

Sections, in file order:


| Keyword                                  | Holds                                                                                                                                                                                        |
| ---------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `RULESET` … `ENDRULESET`                 | `NAME` and `FULLNAME` (stored with the project), `LABELS` (see [Ruleset labels](how-rules-run.md#ruleset-labels)), `FORMAT DataModel`, and the deployed BEMBase, Screens, and ToolTips paths |
| `TRANSFORMATIONS` … `ENDTRANSFORMATIONS` | The model copies and their prefixes. See [Transforms](how-rules-run.md#transforms)                                                                                                           |
| `TABLEFILES`                             | CSV lookup tables. See [Tables and libraries](tables-and-libraries.md)                                                                                                                       |
| `LIBRARYFILES`                           | Library object files                                                                                                                                                                         |
| `RULEFILES`                              | Property-rule files (`RULE` / `RULE NEW`)                                                                                                                                                    |
| `TABLELIST` … `END`                      | Tables in the residential `Name( "file", searchCols, dataCols )` form. 2025 lists `T24RSlabEdgeInsulationTable` here                                                                         |
| `RULELISTFILES`                          | Rulelist files, mostly basenames in `shared/`: `Rules_Default_MFam.rule`, `Rules_Default_ResHVAC.rule`, `Rules_CSE_Simulation_Res.rule`, `CF1RPRF01E_Master.rule`, …                         |
| `RULESUBSET` … `ENDRULESUBSET`           | Named table bundles with their own file hashes. See [Subsets](tables-and-libraries.md#subsets)                                                                                               |


`T24N_2019.txt`, `T24N_2022.txt`, and `T24N_2028.txt` follow the same layout for their code years.

### SFam (`Rules-2025.txt`)

The single-family manifest keeps the CBECC-Res layout. Its long header comment (Sections 1 through 4) is the format specification.


| Keyword                                                                     | Holds                                                                                                                                            |
| --------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `RULESET_STRUCT_VERSION`                                                    | Manifest format, currently `5`. Version 5 added the fourth `RULELIST` flag                                                                       |
| `RULESETID`, `RULESETVERSION`                                               | Identity strings (`"CA Residential 2025"`)                                                                                                       |
| `BEMBASEFILE`, `SCREENSFILE`, `TOOLTIPSFILE`                                | Same roles as in the NRMF manifest                                                                                                               |
| `TABLELIST` … `END`                                                         | `Name( "file.csv", searchColumnCount, dataColumnCount )`                                                                                         |
| `DATATYPES`, `RANGES`, `SYMBOLS`, `MAXCHILD`, `RESETS`, `UNIQUEASSIGNMENTS` | Side files. See [Screens and side files](screens-and-side-files.md)                                                                              |
| `LIBRARY`                                                                   | A library file; may repeat (`Library.txt`, `Library_Schedules-T24N.rule`)                                                                        |
| `RULEFILE`                                                                  | A rulelist file; may repeat                                                                                                                      |
| `RULESUBSET` … `ENDRULESUBSET`                                              | Named table bundles (`25SFam_HourlyMultTables`, `SFam25_CUACTables`, `SFamRuleSubsetFileHashes`). See [Subsets](tables-and-libraries.md#subsets) |
| `ENDFILE`                                                                   | End of the manifest                                                                                                                              |


`RULELIST` blocks can also sit inline in the manifest after the `RULEFILE` lines. `Rules-2025.txt` defines `Default_CodeVersion_RptGenUI` and sets `Proj:EnergyCodeYearNum = { 2025 }` that way.

## File types

These extensions and names are what the compiler and the UI read from `RulesetSrc`.


| Type                                                                                               | Purpose                                                                                      |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `.rule`                                                                                            | Property rules or rulelists: defaults, checks, standard design, simulation export, reporting |
| `T24N_*.txt` / `Rules-*.txt`                                                                       | Year manifests                                                                               |
| `BEMBase*.txt`                                                                                     | Classes and properties. See [BEMBase and enums](bembase.md)                                  |
| `BEMEnums*.txt` / `* BEMEnums.txt`                                                                 | Enumeration symbol lists                                                                     |
| `* Screens.txt` / `Screens_Res*.txt`                                                               | UI tabs and controls                                                                         |
| `* ToolTips.txt`                                                                                   | Hover and status-bar help                                                                    |
| `.csv`                                                                                             | Lookup tables                                                                                |
| `.rtf`                                                                                             | Help topics (diagrams, exceptions, DHW)                                                      |
| `Library*.txt` / `Library_*.rule`                                                                  | Library components                                                                           |
| `Datatype.txt`, `Ranges.txt`, `Symbols.txt`, `MaxChild.txt`, `Resets.txt`, `UniqueAssignments.txt` | SFam side files (`Datatype-22.txt` for 2022)                                                 |
| `.jpg` / `.png`                                                                                    | Screen graphics                                                                              |
| `T24SFam/To-Docu/*.xlsx`                                                                           | Authoring workbooks for SFam CSVs; not compiled                                              |




## What each folder holds

The same kinds of file are split across the three folders by which ruleset compiles them.

- `shared/`: `RTF/`, `Tables/`, `BEMBase_*.txt`, `BEMEnums_*.txt`, `Screens_Res*.txt`, the shared `Rules_*.rule` lists, `Library_Res.txt`, `CF1RPRF01E_*.rule`, `Rules_SubsetFileHashes.rule`, and screen images.
- `T24NRMF/`: `RTF/`, `Tables/` (with `TableSizing/T24N_2019/`, `T24N_2022/`, `T24N_2025/`), the `T24N_YYYY.txt` manifests, year enums and screens, `T24N ToolTips.txt`, and the domain `.rule` files.
- `T24SFam/`: `RTF/`, `Tables/`, `To-Docu/`, the `Rules-YYYY.txt` manifests, `CAR22` / `CAR25` enums and screens, the ToolTips files, the side files, and the `Rules_*.rule` lists.

NRMF owns the commercial property rules. Multifamily reuses the shared residential defaulting, CSE, CUAC, and CF1R lists through `RULELISTFILES`. SFam has its own parallel lists. Class names differ between the two: SFam uses `Zone` and `HVACSys`, where NRMF multifamily uses `ResZn` and `ResHVACSys`.

`shared/Rules_SubsetFileHashes.rule` is listed in both manifests. `Multifam-BackwardCompatRuleLists.rule` is listed only in `T24N_2022.txt`; it is commented out in 2025 and 2028.

## Naming

NRMF file names are domain first, often `Area-Topic.rule`, with a year suffix where code years diverge (`-T24N.rule`, `-T24N_2019.rule`). Example: `HVACSecondary-CoilCooling-DX.rule`. The template's rule is `<AcmSection>-<Description>.rule` in CamelCase; see [File conventions](rules.md#file-conventions).


| Pattern                            | Domain                                                                |
| ---------------------------------- | --------------------------------------------------------------------- |
| `Project-*`                        | Project, climate, forms, NRCC-PRF                                     |
| `Building-*`                       | Building classification, air balance, additions and alterations       |
| `Space-*`                          | Space loads, ventilation, exhaust, occupants                          |
| `ThermalZone-*`                    | Zone controls, sizing, ventilation                                    |
| `OpaqueEnvelope-*`                 | Walls, roofs, floors, doors, insulation                               |
| `Fenestration-*`                   | Window and skylight area and properties                               |
| `Lighting-*`                       | Interior lighting power, schedules, NRCC-PRF                          |
| `Daylighting_*`                    | Daylit zones (`Daylighting_Spc.rule`, `Daylighting_ThrmlZn.rule`)     |
| `HVACPrimary-*`                    | Plant: boilers, chillers, towers, pumps                               |
| `HVACSecondary-*`                  | Air systems, fans, coils, terminals, VRF                              |
| `Res*` / `Multifamily*`            | Residential objects inside the NRMF ruleset                           |
| `WaterHeater*` / `ResWaterHeater*` | Domestic hot water                                                    |
| `Reporting-*`                      | Detailed reporting                                                    |
| `Library_*`                        | Baseline libraries                                                    |
| `Rules_*`                          | Rulelists: defaulting, CSE, EnergyPlus, budget, CUAC, post-sim, batch |
| `Ruleset-Version-YYYY.rule`        | Year-specific constants                                               |
| `*-NRCCPRF.rule`                   | Compliance-form XML                                                   |


SFam and `shared/` names are pipeline first, `Rules_<phase>_<system>.rule`: `Rules_Default*`, `Rules_CSE_Simulation*`, `Rules_BudgetConversion*`, `Rules_Results*`, `Rules_ModelChecks.rule`, `Rules_ProposedModelPrep.rule`, `Rules_CUAC*`, and `CF1RPRF01E_*`. The batch-run list is `BatchRuns.rule` in SFam and `Rules_BatchRuns.rule` in NRMF.

## Adding a `.rule` file

A new rule file is unused until the year manifest lists it and a compile succeeds.

1. Pick the folder: `T24NRMF`, `T24SFam`, or `shared`.
2. Match the style of the neighboring files. Property-rule files hold only `RULE` blocks; rulelist files hold only `RULELIST` blocks. See [Rulelists](rulelists.md#rulelist-or-property-rule).
3. Register the file in the year manifest: `RULEFILES` or `RULELISTFILES` for NRMF, `RULEFILE` for SFam. A `shared/` file has to be listed in every manifest that should ship it.
4. Recompile and read the compile log. See [Compile](compile.md).

