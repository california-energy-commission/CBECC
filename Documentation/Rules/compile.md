# Ruleset Compilation

Ruleset source code must be compiled for execution within CBECC. The compiler syntax is covered elsewhere (see below), but several common compilation tasks have been baked into batch files for consistency and ease of use. Output from these commands are two binaries per ruleset: a BEMBase `.bin` and a ruleset `.bin`. The UI and CLI load those binaries; they do not read `RulesetSrc/` at analysis time. This page is the author's view. Compiler flags are in [BEMCompiler](../Core/bemcompiler.md), and CLI compile arguments are in [CBECC-CLI](../CLI/cli.md).

## Compiler batch files

Run the compiler batch files from `CBECC/`. Each calls a year's compiler with `--compileDM --compileRules`.

| Batch | Compiler | Compiles |
|-------|----------|----------|
| `CompileRules-T24_2025.bat` | `BEMCompiler25.exe` | NRMF 2025 (`T24N_2025.txt`) |
| `CompileRules_SFam_2025.bat` | `BEMCompiler25.exe` | SFam 2025 (`Rules-2025.txt`) |
| `CompileRules_ALL_2025.bat` | `BEMCompiler25.exe` | Both 2025 rulesets |
| `CompileRules-T24N_2022.bat` | `BEMCompiler22c.exe` | NRMF 2022 |
| `CompileRules-T24_2028.bat` | `BEMCompiler28.exe` | NRMF 2028 |

There is no batch file for the SFam 2022 or 2028 manifests currently. See compiler docs for instructions on how to build your own binaries. 

The NRMF batch file passes `BEMBase.txt`, `T24N_2025 BEMEnums.txt`, and `T24N_2025.txt`. The SFam batch file passes `BEMBase-SFam.txt`, `CAR25 BEMEnums.txt`, and `Rules-2025.txt`. The full command lines are in [BEMCompiler](../Core/bemcompiler.md).

## Logs

`--rulesLog` is relative to `CBECC/`. The compiler rewrites that file on every run. On a nonzero exit (i.e., an abnormal exit likely caused by a program error) the compiler names it and the script pauses; the error detail is in the file. `CompileRules_ALL_2025.bat` still compiles SFam after an NRMF error.

| Batch | Log under `CBECC/` |
|-------|--------------------|
| `CompileRules-T24_2025.bat` | `_T24-2025 Rules Log.out` |
| `CompileRules_SFam_2025.bat` | `_Rules-SFam-2025 Log.out` |
| `CompileRules_ALL_2025.bat` | Both 2025 logs, NRMF then SFam |
| `CompileRules-T24N_2022.bat` | `_T24N-2022 Rules Log.out` |
| `CompileRules-T24_2028.bat` | `_T24-2028 Rules Log.out` |

The first step of any ruleset source addition or change is confirming the files compile cleanly (no errors).

## Shared path

`--sharedPath1="../RulesetSrc/shared/"` (CLI `-sharedPath`) is the second folder the compiler checks. When a file names another file, the compiler looks in that file's folder first, then in `shared/`. For example, `BEMBase.txt` names `BEMBase_Res Zones.txt`. That file is not next to `BEMBase.txt` in `RulesetSrc/`, so the compiler reads `RulesetSrc/shared/BEMBase_Res Zones.txt`.

`--compileDM` runs first and writes the BEMBase `.bin`. It reads `BEMBase.txt` (SFam: `BEMBase-SFam.txt`) and the enums file. In BEMBase, record type `2` includes another BEMBase file: `2, "BEMBase_Res Zones.txt"` is `shared/BEMBase_Res Zones.txt`. In the enums file, record type `3` is that include (`3, "BEMEnums_Res HVACSys.txt"`). A type `2` there is one symbol choice, not an include. `BEMBase-SFam.txt` includes `T24SFam\BEMBase_Res CUAC.txt`, which the first lookup finds under `RulesetSrc/T24SFam/`.

`--compileRules` runs second and writes the ruleset `.bin`. It reads the year manifest. `RULELISTFILES` names such as `Rules_Default_MFam.rule`, and table paths such as `Tables\HPWHData_NEEA.csv`, are not under `T24NRMF/` and come from `shared/`.

## What is in the `.bin`

Each 2025 ruleset compiles to two binaries under `CBECC/Data/Rulesets/`. The UI and CLI load these paths.

| Compiled output (2025) | Path under `CBECC/` |
|------------------------|---------------------|
| NRMF BEMBase | `Data/Rulesets/T24_2025/T24_2025 BEMBase.bin` |
| NRMF ruleset | `Data/Rulesets/T24_2025.bin` |
| SFam BEMBase | `Data/Rulesets/CA Res 2025/CAR25 BEMBase.bin` |
| SFam ruleset | `Data/Rulesets/CA Res 2025.bin` |

The ruleset `.bin` holds the compiled rules, tables, and libraries. Screens, ToolTips, RTF help, and images stay as separate files.

## Deployed files

After a successful compile, that batch copies screens, ToolTips, RTF, and images into the ruleset folder. Paths below are under `CBECC/`. `CompileRules_ALL_2025.bat` runs the 2025 NRMF copies, then the 2025 SFam copies.

**2025 NRMF** (`CompileRules-T24_2025.bat`):

| Source | Deployed to |
|--------|-------------|
| `T24NRMF/T24N_2025 Screens.txt` | `Data/Rulesets/T24_2025/T24_2025 Screens.txt` |
| `T24NRMF/T24N ToolTips.txt` | `Data/Rulesets/T24_2025/T24_2025 ToolTips.txt` |
| `T24NRMF/RTF/*`, `shared/RTF/*` | `Data/Rulesets/T24_2025/RTF/` |
| `shared/Screens_Res_2025.txt`, `T24NRMF/*.jpg`, `shared/*.jpg`, `shared/*.png` | `Data/Rulesets/T24_2025/` |

**2025 SFam** (`CompileRules_SFam_2025.bat`):

| Source | Deployed to |
|--------|-------------|
| `T24SFam/CAR25 Screens.txt` | `Data/Rulesets/CA Res 2025/` |
| `T24SFam/T24R ToolTips.txt` | `Data/Rulesets/CA Res 2025/CAR25 ToolTips.txt` |
| `T24SFam/RTF/*` | `Data/Rulesets/CA Res 2025/RTF/` |
| `shared/*.jpg`, `shared/*.png` | `Data/Rulesets/CA Res 2025/` |

**2022 NRMF** (`CompileRules-T24N_2022.bat`). The residential screens file is renamed on the way out:

| Source | Deployed to |
|--------|-------------|
| `T24NRMF/T24N_2022 Screens.txt` | `Data/Rulesets/T24N_2022/T24N_2022 Screens.txt` |
| `T24NRMF/T24N ToolTips.txt` | `Data/Rulesets/T24N_2022/T24N_2022 ToolTips.txt` |
| `T24NRMF/RTF/*`, `shared/RTF/*` | `Data/Rulesets/T24N_2022/RTF/` |
| `shared/Screens_Res-2022.txt` | `Data/Rulesets/T24N_2022/Screens_Res.txt` |
| `T24NRMF/*.jpg`, `shared/*.jpg` | `Data/Rulesets/T24N_2022/` |

**2028 NRMF** (`CompileRules-T24_2028.bat`). Residential screens keep the 2025 source name:

| Source | Deployed to |
|--------|-------------|
| `T24NRMF/T24N_2028 Screens.txt` | `Data/Rulesets/T24_2028/T24_2028 Screens.txt` |
| `T24NRMF/T24N ToolTips.txt` | `Data/Rulesets/T24_2028/T24_2028 ToolTips.txt` |
| `T24NRMF/RTF/*`, `shared/RTF/*` | `Data/Rulesets/T24_2028/RTF/` |
| `shared/Screens_Res_2025.txt` | `Data/Rulesets/T24_2028/Screens_Res_2025.txt` |
| `T24NRMF/*.jpg`, `shared/*.jpg` | `Data/Rulesets/T24_2028/` |
| `shared/*.png` | `Data/Rulesets/T24_2025/` |

A screen or ToolTips change only needs this copy step, not a recompile. Compiling through CBECC-CLI (`-CompileDataModel`, `-CompileRuleset`) calls the same engine functions but does not copy these files. After a CLI-only compile, run the batch's copy section or copy them yourself.

A quick screen test edits the deployed copy. See [Screens and side files](screens-and-side-files.md#screens).

Analysis also needs weather files. They are not part of the ruleset. `CBECC/Data/CBECC-25.ini` points `WeatherPath` at `Weather/2025/`, `CBECC-22.ini` at `Weather/2022/`, and `CBECC-28.ini` at `Weather/2028/`.

## Authoring checks

These are the mistakes the compile log and the analysis runs catch most often.

1. Recompile after any syntax change and read the log before calling the edit done.
2. Use `{ }` only on a rulelist right-hand side.
3. In a check clause, return `UNCHANGED` when not posting an error.
4. Guard arithmetic with `IfValidAnd` / `ValidOr` so an undefined input is not evaluated.
5. A file under `shared/` must be listed in every manifest that should ship it.
6. Large hourly tables belong in a `RULESUBSET` so the hash table covers them. See [Subsets](tables-and-libraries.md#subsets).

## Where the parsers live

All in the 'CBECC core' repository ([CBECC-software/cbecc](https://github.com/CBECC-software/cbecc)); cite them, do not edit them here.

| 'CBECC core' file | Role |
|-------------|------|
| `src/BEMProc/expRuleFile.cpp` | Parses manifests, `RULE` / `RULELIST` files, and tables |
| `src/BEMProc/expFormula.c` | Expression parser, `functable[]`, evaluation |
| `src/BEMCmpMgr/BEMCmpMgrCom.cpp` | NRMF analysis steps |
| `src/BEMCmpMgr/BEMCmpMgrRes.cpp` | SFam analysis stages |
