# CBECC-Dev documentation

Three manuals cover current development. Pick the one that matches the job.

| Folder | For | Start at |
|--------|-----|----------|
| [Rules/](Rules/README.md) | Writing and compiling the Title 24 rulesets under `RulesetSrc/` (#1021) | [Rules/README.md](Rules/README.md) |
| [CLI/](CLI/README.md) | Running CBECC-CLI: modes, arguments, OptionsCSV, and translating a UI INI (#675) | [CLI/README.md](CLI/README.md) |
| [Core/](Core/README.md) | How the shipped binaries fit together: BEMCompiler, the Compliance Manager DLL, and UI INI files | [Core/README.md](Core/README.md) |

Engine source of truth is [CBECC-software/cbecc](https://github.com/CBECC-software/cbecc). The CLI and Core pages are written here so rule authors and vendors can use them without cloning the engine.

## End-user product manuals

- [quick-start-guide/quick-start-guide.md](quick-start-guide/quick-start-guide.md)
- `CBECC-25_UserManual_NRMF.pdf`
- `CBECC-25_UserManual_SFam.pdf`

These describe the CBECC user interface, not ruleset authoring.

`CEC Compliance Manager software docu.docx` (updated about November 2025) is the maintained write-up of the Compliance Manager DLL for vendors who call it directly. [Core/compliance-manager-api.md](Core/compliance-manager-api.md) points into it. It is not CLI documentation.

## Supporting workbooks (not narrative docs)

- `T24N/`, `T24Res/`: ACM and table workbooks that feed ruleset CSVs ([Tables and libraries](Rules/tables-and-libraries.md#where-table-data-comes-from))
- `S901G/`, `SDD/`: older ASHRAE 90.1 Appendix G and SDD workbooks
- `WeatherData/`: weather data used by documentation or tests

## Historical material

`Archive/` and `Testing/` hold Word, PDF, and SVN-era files. They are useful source material, but they are old or written for SVN, SourceForge, or 2013–2016 training. Do not cite them as current.

| File | What it was | Use now |
|------|-------------|---------|
| `Archive/CEC ACM Compliance Engine Func Req_PAC Review dsp.docx` | 2011 functional requirements (FRS) v0.6; sections 4–5 are still the best historical overview of the language and data model | Mined into [Rules](Rules/README.md); not current |
| `Archive/Res Ruleset Dev Training Topics Aug-2016.docx` | SFam rulelist onboarding | Historical; current form is [Rulelists](Rules/rulelists.md) |
| `Archive/Res Ruleset Dev Webinars Oct-2014.docx` | Webinar notes from the same era | Historical |
| `Archive/CBECC-Res Code Repository.docx` | SourceForge SVN checkout | Obsolete; this project is the GitHub `CBECC-Dev` repository |
| `Archive/CEC Compliance Manager (res) software docu.pdf` | Older SFam Compliance Manager notes | Use the 2025 Word doc above and [Core/compliance-manager-api.md](Core/compliance-manager-api.md) |
| `Archive/CF1R XML Rpt Schemas/` | Archived CF1R XSD / XSLT | Reporting-schema work, not rule authoring |
| `Archive/ResDHW/` | Legacy DHW engine text | Historical |
| `Testing/CBECC-Com_RegressionTestingProtocol.txt`, `Testing/BatchComparison_rXXXX_To_rXXXX.xlsx` | SVN trunk-merge regression testing for CBECC-Com | Not the current workflow. Use [CLI/cli.md](CLI/cli.md), the wiki [Testing](https://github.com/NOR-Codes-Stds/CBECC-Dev/wiki/Testing) page, and [`Projects/README.md`](../Projects/README.md) |
