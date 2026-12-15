# CBECC core

How the shipped CBECC binaries fit together: the compiler, the Compliance Manager API, and UI configuration. These pages live in this rules repository so authors and vendors can use them without cloning the engine.

**Source of truth for behavior:** [CBECC-software/cbecc](https://github.com/CBECC-software/cbecc) (`src/CBECC-CLI`, `src/BEMCompiler`, `src/BEMCmpMgr`, `src/BEMProc`, `src/CBECCUI`).

Writing `.rule` files is in [Rules](../Rules/README.md). Running analysis headless is in [CLI](../CLI/README.md).

## Modules

Each module builds to year-suffixed names (`22`, `25`, `28` = code year). In this repository they sit under `CBECC/`.

| Module | Role |
|--------|------|
| **BEMProc** | Parses and compiles data-model and ruleset source; applies rules at analysis time |
| **BEMCmpMgr** | Compliance analysis steps, report-generator contact, results export |
| **OS_Wrap** | OpenStudio / EnergyPlus wrapper (NRMF) |
| **BEMCompiler** | Command-line utility that compiles BEMBase and ruleset text to `.bin` |
| **CBECC-CLI** | Headless compile, single-model analysis, and batch for NRMF and SFam |
| **BEMProcUI** | Screen-definition DLL for the tabbed UI |
| **CBECCUI** | Main Windows UI (`CBECC-25.exe`) |
| **BEMTest** | Internal harness; not a supported product |

One CBECC program runs both rulesets. Their source and binaries stay separate: `T24_YYYY` (NRMF) and `CA Res YYYY` (SFam).

## Pages

- [BEMCompiler](bemcompiler.md): compiler flags and the `CompileRules-*.bat` command lines.
- [Compliance Manager API](compliance-manager-api.md): DLL exports for vendors who link the engine instead of calling the CLI.
- [INI files](ini.md): UI configuration, its sections, and which keys are UI-only.

OptionsCSV notes on report generation and security logging are in [`internal/`](internal/README.md) and are not for the public wiki.
