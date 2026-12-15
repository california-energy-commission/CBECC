# INI files (UI configuration)

The CBECC Windows UI stores paths and options in an INI file. CBECC-CLI does not read INI files. To reproduce a UI analysis on the CLI, see [INI to CLI](../CLI/ini-to-cli.md).

**Source of truth for the UI tables:** `src/CBECCUI/MainFrm.cpp` (`PopulateAnalysisOptionsString`, `saCECNonResAnalOpts`) in [CBECC-software/cbecc](https://github.com/CBECC-software/cbecc).

## Checked-in INI files

| File | Contents |
|------|----------|
| [`CBECC/CBECC-25.ini`](../../CBECC/CBECC-25.ini) | Stub: `[paths] DataPath=Data\` |
| [`CBECC/Data/CBECC-25.ini`](../../CBECC/Data/CBECC-25.ini) | Working development config. Paths are relative to `CBECC/Data/` (`WeatherPath=..\..\Weather\2025\`), `[files]` names both the NRMF and SFam 2025 binaries, and `[options]` turns on developer settings (`DeveloperMenu=1`, `AllowBlankSlate=1`, `StoreBEMDetails=1`, `AnalysisThruStep=8`, …) |
| [`CBECC-Res-64/Data/CBECC-Res25.ini`](../../CBECC-Res-64/Data/CBECC-Res25.ini) | Commented SFam example (`[paths]`, `[files]`, `[options]`, tree colors) |

## How the UI feeds analysis

`PopulateAnalysisOptionsString`:

1. Reads selected keys from `[options]` (or a batch alternate section).
2. Optionally reads `[proxy]` and the `[paths]` `EnergyPlusPath` and `CSEPath`.
3. Builds an OptionsCSV string.
4. Passes that string into the same Compliance Manager APIs the CLI uses.

INI is the UI's configuration store; OptionsCSV is the analysis API. They overlap but are not the same thing. The UI often copies a key into OptionsCSV only when it differs from the table default, so a live OptionsCSV string can be shorter than `[options]`.

## Sections

| Section | Role |
|---------|------|
| `[paths]` | Directories: data, projects, weather, EnergyPlus, CSE, rulesets |
| `[files]` | Compiled BEMBase and ruleset file names |
| `[options]` | Analysis and UI flags |
| `[proxy]` | Proxy type, address, credentials |
| `[limits]` | UI numeric limits (often empty) |
| `[DefaultNames]` | Default object names in the tree |
| `[AppendToTreeEntries]` | Extra property text on tree nodes |
| `[TextColors]` | RGB for user / default / library / simulation-result text |

## `[paths]` and `[files]`

| Key | Meaning |
|-----|---------|
| `DataPath` | Install `Data\` (stub INI) |
| `ProjectsPath` | Default Open-dialog folder |
| `RulesetPath` | Directory of compiled rulesets |
| `WeatherPath` | EPW / DDY weather directory |
| `EnergyPlusPath` | EnergyPlus |
| `CSEPath` | CSE |
| `BEMFile`, `RulesetFile` | NRMF compiled BEMBase and ruleset |
| `SFamBEMFile`, `SFamRulesetFile` | SFam compiled BEMBase and ruleset |

## Analysis options

Most analysis keys in `[options]` have the same name and meaning as OptionsCSV keys; see [OptionsCSV](../CLI/options-csv.md). The exceptions are listed in [INI to CLI](../CLI/ini-to-cli.md#name-mismatches).

## UI-only options

These affect only the Windows UI. Do not pass them to the CLI.

| Key | Role |
|-----|------|
| `DeveloperMenu` | Extra UI menus |
| `AllowBlankSlate` | Allow an empty new project |
| `EnableRulesetSwitching` | Ruleset menu |
| `CompatRulesetVerKey` | Filter the rulesets listed in the UI |
| `EnableRptIncFile` | Report include file |
| `IncludeCompParamStrInToolTip`, `IncludeStatusStrInToolTip` | Tooltip content |
| `ViewFootprintOption` | Geometry view |
| `Batch_AdditionalInputs` | Batch dialog |
| `Batch_IncludeSubdirs` | Batch dialog checkbox (CLI: `-IncludeSubdirs`) |
| `ComplianceReportPrompt` | Which PDF to open after analysis |
| Color and tree keys | Display only |

Report-generator security keys: [internal addendum](internal/options-csv-private.md).

## `[proxy]`

| Key | Notes |
|-----|-------|
| `UseProxyServerSettings` | UI toggle |
| `ProxyServerAddress` | `host:port` |
| `ProxyServerType` | `Http` (CBECC default), `Socks5`, `Default`, `No`, `HttpCaching`, `FtpCaching` |
| `ProxyServerCredentials` | Internal only; do not publish |

## `[TextColors]`

RGB triplets such as `UndefinedR/G/B`, `ProgDefault*`, `RuleDefault*`, `RuleLibrary*`, `RuleDefined*`, `UserDefault*`, `UserLibrary*`, `UserDefined*`, and `SimResult*`. UI only.
