# Architecture data

Machine-readable architecture of MISSY R2 0.4.40 and the linked MISSY analysis page, documented as one software system. The data files are in the repository folder [`architecture/`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/tree/main/architecture). For the diagrams and the identifier rules, see [Architecture and codes](Architecture).

This is a model of the browser software. It is not a running F Prime flight or ground system, and the generated C++ test scaffolds have not been compiled or run.

## Summary

| Item | Value |
|---|---|
| Version | 0.4.40 |
| Source components | 114 |
| Static functions | 15071 |
| Linked MISSY inline facets | 12 |
| Topology diagrams | 12 |
| Dictionary commands / telemetry / events / parameters | 11 / 6 / 3 / 1 |
| Retired (reserved) function codes | 7 |
| Linked MISSY source unchanged after removing ID comments | yes |
| Native FPP tools passed | yes |
| Browser interview questions (EN / ZH) | 16 / 60 |
| Browser-generated runs / separate telemetry baseline runs | 4 / 20 |
| Physical microphone tested | no |
| Generated C++ tests executed | no |

Privacy rule of the coded dispatcher: Only identifiers, counters, status and durations are retained. No arguments, speech transcripts, sample names or profile values are logged.

## Native tool checks

FPP 3.4.0, fprime-layout 1.0.4. C++ status: Generated test scaffolds; not compiled or executed.

| Tool | Arguments | Exit code |
|---|---|---|
| `fpp-check` | `—` | 0 |
| `fpp-to-layout` | `-d architecture/layouts` | 0 |
| `fpp-to-dict` | `-d architecture/dictionaries -p 0.4.40` | 0 |
| `fpp-to-json` | `-d architecture/ast` | 0 |
| `fpp-to-cpp` | `-u -a -d architecture/generated-cpp -p $PROJECT` | 0 |

## Coded command ports (browser runtime)

| Port | Code | Opcode | Kind | Handler | Function |
|---|---|---|---|---|---|
| Voice.Submit | `R2-C0080-CMD001` | 5242881 | sync | `js/ui/voice_builder.js` · `applyInput` | `R2-C0080-F00047` |
| Batch.Generate | `R2-C0050-CMD002` | 3276802 | async | `js/ui/batch_runs.js` · `B.run` | `R2-C0050-F00049` |
| Missy.Open | `R2-C0080-CMD003` | 5242883 | sync | `js/ui/voice_builder.js` · `quality` | `R2-C0080-F00078` |

Dispatcher states: IDLE, RUNNING, COMPLETE, FAILED.

## Operator dictionary (model contract)

Generated with `fpp-to-dict`. It describes workbench and linked-MISSY operations; it is not a claim that a native GDS connection runs.

| Kind | Name | ID |
|---|---|---|
| Command | `MISSYR2.operator.SUBMIT_OPTION` | 1879048208 |
| Command | `MISSYR2.operator.GENERATE_RUNS` | 1879048209 |
| Command | `MISSYR2.operator.OPEN_MISSY` | 1879048210 |
| Command | `MISSYR2.operator.STATUS` | 1879048211 |
| Command | `MISSYR2.operator.LOAD_RDMLT` | 1879048212 |
| Command | `MISSYR2.operator.APPLY_SOP` | 1879048213 |
| Command | `MISSYR2.operator.SHOW_RESULTS` | 1879048214 |
| Command | `MISSYR2.operator.SHOW_CONTROL_PANEL` | 1879048215 |
| Command | `MISSYR2.operator.SHOW_CURVES` | 1879048216 |
| Command | `MISSYR2.operator.SESSIONMINUTES_PRM_SET` | 1879048217 |
| Command | `MISSYR2.operator.SESSIONMINUTES_PRM_SAVE` | 1879048218 |
| Telemetry | `MISSYR2.operator.CommandCount` | 1879048224 |
| Telemetry | `MISSYR2.operator.FailureCount` | 1879048225 |
| Telemetry | `MISSYR2.operator.LastDurationMs` | 1879048226 |
| Telemetry | `MISSYR2.operator.LoadedRuns` | 1879048227 |
| Telemetry | `MISSYR2.operator.ResultRows` | 1879048228 |
| Telemetry | `MISSYR2.operator.ChartCount` | 1879048229 |
| Event | `MISSYR2.operator.Started` | 1879048240 |
| Event | `MISSYR2.operator.Completed` | 1879048241 |
| Event | `MISSYR2.operator.Failed` | 1879048242 |
| Parameter | `MISSYR2.operator.SessionMinutes` | 1879048256 |

## Topology groups

| Group | Components | Diagram |
|---|---|---|
| Analysis And Acceptance | `R2-C0018`, `R2-C0019`, `R2-C0020`, `R2-C0021`, `R2-C0022` | [PNG](images/arch-AnalysisAndAcceptance.png) · [SVG](images/arch-AnalysisAndAcceptance.svg) |
| Assay And Language Data | `R2-C0003`, `R2-C0004`, `R2-C0005`, `R2-C0006`, `R2-C0007`, `R2-C0008`, `R2-C0009`, `R2-C0010`, `R2-C0011`, `R2-C0012`, `R2-C0013`, `R2-C0014`, `R2-C0015`, `R2-C0016` | [PNG](images/arch-AssayAndLanguageData.png) · [SVG](images/arch-AssayAndLanguageData.svg) |
| Bundled Analysis | `R2-C0085`, `R2-C0086`, `R2-C0087` | [PNG](images/arch-BundledAnalysis.png) · [SVG](images/arch-BundledAnalysis.svg) |
| Developer Tooling | `R2-C0088`, `R2-C0107`, `R2-C0089`, `R2-C0111`, `R2-C0113`, `R2-C0112`, `R2-C0090`, `R2-C0108`, `R2-C0106`, `R2-C0109`, `R2-C0114`, `R2-C0110` | [PNG](images/arch-DeveloperTooling.png) · [SVG](images/arch-DeveloperTooling.svg) |
| Instrument And Chemistry | `R2-C0024`, `R2-C0025`, `R2-C0026`, `R2-C0027`, `R2-C0028`, `R2-C0029`, `R2-C0030`, `R2-C0031`, `R2-C0032`, `R2-C0033`, `R2-C0034`, `R2-C0035`, `R2-C0036`, `R2-C0037` | [PNG](images/arch-InstrumentAndChemistry.png) · [SVG](images/arch-InstrumentAndChemistry.svg) |
| Linked MISSYFeatures | `R2-C0086-S001`, `R2-C0086-S002`, `R2-C0086-S003`, `R2-C0086-S004`, `R2-C0086-S006`, `R2-C0086-S007`, `R2-C0086-S008`, `R2-C0086-S009`, `R2-C0086-S010`, `R2-C0086-S011`, `R2-C0086-S012`, `R2-C0086-S013` | [PNG](images/arch-LinkedMISSYFeatures.png) · [SVG](images/arch-LinkedMISSYFeatures.svg) |
| Presentation And Navigation | `R2-C0001`, `R2-C0091`, `R2-C0092`, `R2-C0093`, `R2-C0094`, `R2-C0095`, `R2-C0002`, `R2-C0096`, `R2-C0097`, `R2-C0098`, `R2-C0099`, `R2-C0100`, `R2-C0101`, `R2-C0102`, `R2-C0103`, `R2-C0105`, `R2-C0017`, `R2-C0023`, `R2-C0047`, `R2-C0048`, `R2-C0051`, `R2-C0052`, `R2-C0053`, `R2-C0054`, `R2-C0055`, `R2-C0056`, `R2-C0057`, `R2-C0059`, `R2-C0060`, `R2-C0061`, `R2-C0079`, `R2-C0083`, `R2-C0084` | [PNG](images/arch-PresentationAndNavigation.png) · [SVG](images/arch-PresentationAndNavigation.svg) |
| Profiles And Voice | `R2-C0049`, `R2-C0050`, `R2-C0058`, `R2-C0080`, `R2-C0081`, `R2-C0082` | [PNG](images/arch-ProfilesAndVoice.png) · [SVG](images/arch-ProfilesAndVoice.svg) |
| RDMLt And Procedures | `R2-C0038`, `R2-C0039`, `R2-C0040`, `R2-C0041`, `R2-C0042`, `R2-C0043`, `R2-C0044`, `R2-C0045`, `R2-C0046` | [PNG](images/arch-RDMLtAndProcedures.png) · [SVG](images/arch-RDMLtAndProcedures.svg) |
| Technician And Training | `R2-C0104`, `R2-C0062`, `R2-C0063`, `R2-C0064`, `R2-C0065`, `R2-C0066`, `R2-C0067`, `R2-C0068`, `R2-C0069`, `R2-C0070`, `R2-C0071`, `R2-C0072`, `R2-C0073`, `R2-C0074`, `R2-C0075`, `R2-C0076`, `R2-C0077`, `R2-C0078` | [PNG](images/arch-TechnicianAndTraining.png) · [SVG](images/arch-TechnicianAndTraining.svg) |
| Operator to PCR analysis workflow | `R2-C0080`, `R2-C0058`, `R2-C0050`, `R2-C0027`, `R2-C0020`, `R2-C0042`, `R2-C0059`, `R2-C0086` | [PNG](images/arch-OperatorAndReview.png) · [SVG](images/arch-OperatorAndReview.svg) |
| Complete source component inventory | `R2-C0001`, `R2-C0091`, `R2-C0092`, `R2-C0093`, `R2-C0094`, `R2-C0095`, `R2-C0002`, `R2-C0096`, `R2-C0097`, `R2-C0098`, `R2-C0099`, `R2-C0100`, `R2-C0101`, `R2-C0102`, `R2-C0103`, `R2-C0104`, `R2-C0105`, `R2-C0003`, `R2-C0004`, `R2-C0005`, `R2-C0006`, `R2-C0007`, `R2-C0008`, `R2-C0009`, `R2-C0010`, `R2-C0011`, `R2-C0012`, `R2-C0013`, `R2-C0014`, `R2-C0015`, `R2-C0016`, `R2-C0017`, `R2-C0018`, `R2-C0019`, `R2-C0020`, `R2-C0021`, `R2-C0022`, `R2-C0023`, `R2-C0024`, `R2-C0025`, `R2-C0026`, `R2-C0027`, `R2-C0028`, `R2-C0029`, `R2-C0030`, `R2-C0031`, `R2-C0032`, `R2-C0033`, `R2-C0034`, `R2-C0035`, `R2-C0036`, `R2-C0037`, `R2-C0038`, `R2-C0039`, `R2-C0040`, `R2-C0041`, `R2-C0042`, `R2-C0043`, `R2-C0044`, `R2-C0045`, `R2-C0046`, `R2-C0047`, `R2-C0048`, `R2-C0049`, `R2-C0050`, `R2-C0051`, `R2-C0052`, `R2-C0053`, `R2-C0054`, `R2-C0055`, `R2-C0056`, `R2-C0057`, `R2-C0058`, `R2-C0059`, `R2-C0060`, `R2-C0061`, `R2-C0062`, `R2-C0063`, `R2-C0064`, `R2-C0065`, `R2-C0066`, `R2-C0067`, `R2-C0068`, `R2-C0069`, `R2-C0070`, `R2-C0071`, `R2-C0072`, `R2-C0073`, `R2-C0074`, `R2-C0075`, `R2-C0076`, `R2-C0077`, `R2-C0078`, `R2-C0079`, `R2-C0080`, `R2-C0081`, `R2-C0082`, `R2-C0083`, `R2-C0084`, `R2-C0085`, `R2-C0086`, `R2-C0087`, `R2-C0088`, `R2-C0107`, `R2-C0089`, `R2-C0111`, `R2-C0113`, `R2-C0112`, `R2-C0090`, `R2-C0108`, `R2-C0106`, `R2-C0109`, `R2-C0114`, `R2-C0110`, `R2-C0086-S001`, `R2-C0086-S002`, `R2-C0086-S003`, `R2-C0086-S004`, `R2-C0086-S006`, `R2-C0086-S007`, `R2-C0086-S008`, `R2-C0086-S009`, `R2-C0086-S010`, `R2-C0086-S011`, `R2-C0086-S012`, `R2-C0086-S013` | [PNG](images/arch-AllSourceComponents.png) · [SVG](images/arch-AllSourceComponents.svg) |

## Component register

Each code links to its component design document (function codes, source lines and numeric IDs).

| Code | Source file | Ownership | Model | Static functions |
|---|---|---|---|---|
| [`R2-C0001`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0001.md) | `architecture.html` | application | passive | 0 |
| [`R2-C0091`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0091.md) | `assets/json-create-zh.svg` | application | passive | 0 |
| [`R2-C0092`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0092.md) | `assets/json-create.svg` | application | passive | 0 |
| [`R2-C0093`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0093.md) | `assets/json-run-zh.svg` | application | passive | 0 |
| [`R2-C0094`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0094.md) | `assets/json-run.svg` | application | passive | 0 |
| [`R2-C0095`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0095.md) | `assets/missy-logo.svg` | application | passive | 0 |
| [`R2-C0002`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0002.md) | `credits.html` | application | passive | 0 |
| [`R2-C0096`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0096.md) | `css/annunciator.css` | application | passive | 0 |
| [`R2-C0097`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0097.md) | `css/batch.css` | application | passive | 0 |
| [`R2-C0098`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0098.md) | `css/console.css` | application | passive | 0 |
| [`R2-C0099`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0099.md) | `css/i18n.css` | application | passive | 0 |
| [`R2-C0100`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0100.md) | `css/missy-display.css` | application | passive | 0 |
| [`R2-C0101`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0101.md) | `css/missy-startup.css` | application | passive | 0 |
| [`R2-C0102`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0102.md) | `css/missy-workspace.css` | application | passive | 0 |
| [`R2-C0103`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0103.md) | `css/profile-studio.css` | application | passive | 0 |
| [`R2-C0104`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0104.md) | `css/quiz.css` | application | passive | 0 |
| [`R2-C0105`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0105.md) | `css/site.css` | application | passive | 0 |
| [`R2-C0003`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0003.md) | `data/alert-catalogue.js` | application | passive | 3 |
| [`R2-C0004`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0004.md) | `data/assessment-zh.js` | application | passive | 1 |
| [`R2-C0005`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0005.md) | `data/examples.js` | application | passive | 1 |
| [`R2-C0006`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0006.md) | `data/gmo_methods.js` | application | passive | 5 |
| [`R2-C0007`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0007.md) | `data/interface-sounds.js` | application | passive | 0 |
| [`R2-C0008`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0008.md) | `data/lab_sops.js` | application | passive | 3 |
| [`R2-C0009`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0009.md) | `data/mara_methods.js` | application | passive | 5 |
| [`R2-C0010`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0010.md) | `data/missy-native-sops.js` | application | passive | 0 |
| [`R2-C0011`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0011.md) | `data/missy-zh.js` | application | passive | 0 |
| [`R2-C0012`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0012.md) | `data/presets.js` | application | passive | 8 |
| [`R2-C0013`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0013.md) | `data/technician-assessment.js` | application | passive | 0 |
| [`R2-C0014`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0014.md) | `data/workbench-zh-extra.js` | application | passive | 2 |
| [`R2-C0015`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0015.md) | `data/workbench-zh-patterns.js` | application | passive | 2 |
| [`R2-C0016`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0016.md) | `data/workbench-zh.js` | application | passive | 2 |
| [`R2-C0017`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0017.md) | `index.html` | application | passive | 0 |
| [`R2-C0018`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0018.md) | `js/analysis/analysis.js` | application | passive | 91 |
| [`R2-C0019`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0019.md) | `js/analysis/external.js` | application | passive | 140 |
| [`R2-C0020`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0020.md) | `js/analysis/gmo.js` | application | passive | 87 |
| [`R2-C0021`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0021.md) | `js/analysis/mara.js` | application | passive | 97 |
| [`R2-C0022`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0022.md) | `js/analysis/tempstats.js` | application | passive | 14 |
| [`R2-C0023`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0023.md) | `js/architecture_browser.js` | application | passive | 9 |
| [`R2-C0024`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0024.md) | `js/core/chemistry.js` | application | passive | 14 |
| [`R2-C0025`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0025.md) | `js/core/firmware.js` | application | passive | 45 |
| [`R2-C0026`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0026.md) | `js/core/gmoplan.js` | application | passive | 77 |
| [`R2-C0027`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0027.md) | `js/core/instrument.js` | application | passive | 15 |
| [`R2-C0028`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0028.md) | `js/core/materials.js` | application | passive | 19 |
| [`R2-C0029`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0029.md) | `js/core/mixcalc.js` | application | passive | 27 |
| [`R2-C0030`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0030.md) | `js/core/oligo.js` | application | passive | 15 |
| [`R2-C0031`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0031.md) | `js/core/plant.js` | application | passive | 29 |
| [`R2-C0032`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0032.md) | `js/core/qpcr_faults.js` | application | passive | 143 |
| [`R2-C0033`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0033.md) | `js/core/reagents.js` | application | passive | 8 |
| [`R2-C0034`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0034.md) | `js/core/system_architecture.js` | application | passive | 14 |
| [`R2-C0035`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0035.md) | `js/core/templates.js` | application | passive | 37 |
| [`R2-C0036`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0036.md) | `js/core/thermistor.js` | application | passive | 6 |
| [`R2-C0037`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0037.md) | `js/core/util.js` | application | passive | 20 |
| [`R2-C0038`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0038.md) | `js/export/exports.js` | application | passive | 27 |
| [`R2-C0039`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0039.md) | `js/export/mara-evidence.js` | application | passive | 28 |
| [`R2-C0040`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0040.md) | `js/export/missy-sop.js` | application | passive | 27 |
| [`R2-C0041`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0041.md) | `js/export/rdml.js` | application | passive | 19 |
| [`R2-C0042`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0042.md) | `js/export/rdmlt.js` | application | passive | 98 |
| [`R2-C0043`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0043.md) | `js/export/rdmlt_import.js` | application | passive | 31 |
| [`R2-C0044`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0044.md) | `js/export/run_import.js` | application | passive | 27 |
| [`R2-C0045`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0045.md) | `js/export/sop.js` | application | passive | 37 |
| [`R2-C0046`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0046.md) | `js/export/zip.js` | application | passive | 11 |
| [`R2-C0047`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0047.md) | `js/ui/annunciator.js` | application | passive | 87 |
| [`R2-C0048`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0048.md) | `js/ui/app.js` | application | passive | 7 |
| [`R2-C0049`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0049.md) | `js/ui/batch_builder.js` | application | passive | 136 |
| [`R2-C0050`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0050.md) | `js/ui/batch_runs.js` | application | queued | 54 |
| [`R2-C0051`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0051.md) | `js/ui/chart.js` | application | passive | 31 |
| [`R2-C0052`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0052.md) | `js/ui/console_ui.js` | application | passive | 52 |
| [`R2-C0053`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0053.md) | `js/ui/i18n.js` | application | passive | 20 |
| [`R2-C0054`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0054.md) | `js/ui/interface_sound.js` | application | passive | 48 |
| [`R2-C0055`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0055.md) | `js/ui/levels.js` | application | passive | 25 |
| [`R2-C0056`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0056.md) | `js/ui/levels_install.js` | application | passive | 0 |
| [`R2-C0057`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0057.md) | `js/ui/plate_selection.js` | application | passive | 27 |
| [`R2-C0058`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0058.md) | `js/ui/profile_studio.js` | application | passive | 46 |
| [`R2-C0059`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0059.md) | `js/ui/quality.js` | application | passive | 135 |
| [`R2-C0060`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0060.md) | `js/ui/quality_cases.js` | application | passive | 124 |
| [`R2-C0061`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0061.md) | `js/ui/quality_import.js` | application | passive | 90 |
| [`R2-C0062`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0062.md) | `js/ui/quiz_visuals.js` | application | passive | 4 |
| [`R2-C0063`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0063.md) | `js/ui/tech/core.js` | application | passive | 48 |
| [`R2-C0064`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0064.md) | `js/ui/tech/fault_scenarios.js` | application | passive | 10 |
| [`R2-C0065`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0065.md) | `js/ui/tech/guided.js` | application | passive | 66 |
| [`R2-C0066`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0066.md) | `js/ui/tech/t01_sample.js` | application | passive | 36 |
| [`R2-C0067`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0067.md) | `js/ui/tech/t02_step.js` | application | passive | 14 |
| [`R2-C0068`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0068.md) | `js/ui/tech/t03_plate.js` | application | passive | 18 |
| [`R2-C0069`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0069.md) | `js/ui/tech/t04_method.js` | application | passive | 7 |
| [`R2-C0070`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0070.md) | `js/ui/tech/t05_mix.js` | application | passive | 21 |
| [`R2-C0071`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0071.md) | `js/ui/tech/t06_reagents.js` | application | passive | 11 |
| [`R2-C0072`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0072.md) | `js/ui/tech/t07_storage.js` | application | passive | 9 |
| [`R2-C0073`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0073.md) | `js/ui/tech/t08_programme.js` | application | passive | 11 |
| [`R2-C0074`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0074.md) | `js/ui/tech/t09_run.js` | application | passive | 91 |
| [`R2-C0075`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0075.md) | `js/ui/tech/t10_temperature.js` | application | passive | 14 |
| [`R2-C0076`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0076.md) | `js/ui/tech/t11_tube.js` | application | passive | 17 |
| [`R2-C0077`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0077.md) | `js/ui/tech/t12_record.js` | application | passive | 7 |
| [`R2-C0078`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0078.md) | `js/ui/technician_access.js` | application | passive | 33 |
| [`R2-C0079`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0079.md) | `js/ui/transfer-loading.js` | application | passive | 8 |
| [`R2-C0080`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0080.md) | `js/ui/voice_builder.js` | application | passive | 129 |
| [`R2-C0081`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0081.md) | `js/ui/voice_console.js` | application | queued | 87 |
| [`R2-C0082`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0082.md) | `js/ui/voice_interview.js` | application | passive | 233 |
| [`R2-C0083`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0083.md) | `js/ui/workspace.js` | application | passive | 24 |
| [`R2-C0084`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0084.md) | `js/welcome.js` | application | passive | 21 |
| [`R2-C0085`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0085.md) | `missy/control-history.js` | linked-missy | passive | 0 |
| [`R2-C0086`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0086.md) | `missy/index.html` | linked-missy | passive | 11741 |
| [`R2-C0087`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0087.md) | `missy/rdmlt-bridge.js` | linked-missy | passive | 160 |
| [`R2-C0088`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0088.md) | `scripts/build_credits.py` | application | passive | 1 |
| [`R2-C0107`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0107.md) | `scripts/build_fpp_artifacts.py` | application | passive | 2 |
| [`R2-C0089`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0089.md) | `scripts/build_site.py` | application | passive | 4 |
| [`R2-C0111`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0111.md) | `scripts/build_wiki.py` | application | passive | 4 |
| [`R2-C0113`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0113.md) | `scripts/create_walkthrough.py` | application | passive | 5 |
| [`R2-C0112`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0112.md) | `scripts/document_architecture.py` | application | passive | 0 |
| [`R2-C0090`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0090.md) | `scripts/function_catalogue.cjs` | application | passive | 24 |
| [`R2-C0108`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0108.md) | `scripts/generate_architecture.py` | application | passive | 4 |
| [`R2-C0106`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0106.md) | `scripts/python_function_index.py` | application | passive | 1 |
| [`R2-C0109`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0109.md) | `scripts/render_architecture.py` | application | passive | 4 |
| [`R2-C0114`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0114.md) | `tests/browser_full_interview.cjs` | application | passive | 65 |
| [`R2-C0110`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/sdd/R2-C0110.md) | `tests/system_architecture.cjs` | application | passive | 11 |

Total: 114 components, 15071 static functions.

## Linked MISSY facets

| Facet | Section | Container | Static functions |
|---|---|---|---|
| `R2-C0086-S001` | Browser compatibility | `script-1` | 2 |
| `R2-C0086-S002` | Local speech assets | `script-2` | 12 |
| `R2-C0086-S003` | Sounds and voice controls | `script-3` | 78 |
| `R2-C0086-S004` | Startup interface | `script-4` | 12 |
| `R2-C0086-S006` | Chart startup checkpoint | `script-6` | 0 |
| `R2-C0086-S007` | Plotly chart library | `script-7` | 5023 |
| `R2-C0086-S008` | Reader startup checkpoint | `script-8` | 0 |
| `R2-C0086-S009` | Experiments, SOP and results | `script-9` | 3228 |
| `R2-C0086-S010` | Advisory analysis | `script-10` | 305 |
| `R2-C0086-S011` | Extension startup checkpoint | `script-11` | 0 |
| `R2-C0086-S012` | Formats, telemetry and charts | `script-12` | 3080 |
| `R2-C0086-S013` | Immutable source snapshot | `script-13` | 1 |

## Data files

| Path | Content |
|---|---|
| [`architecture/function-catalogue.json`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/function-catalogue.json) | Complete catalogue: components, facets, ports, coverage, all function codes, retired codes |
| [`architecture/function-ids.json`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/function-ids.json) | Append-only identifier registry |
| [`architecture/system.json`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/system.json) | Component system definition, command ports, states, telemetry and privacy rule |
| [`architecture/topology-map.json`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/topology-map.json) | Topology groups, component placement and source dependencies |
| [`architecture/verification.json`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/verification.json) | Verification summary |
| [`architecture/tool-validation.json`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/tool-validation.json) | Native FPP tool runs and exit codes |
| [`architecture/reference-source.json`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/blob/main/architecture/reference-source.json) | Reference archive record |
| [`architecture/fpp/`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/tree/main/architecture/fpp) | FPP component definitions and topologies (SoftwareInventory, OperatorAndReview, FrameworkTypes) |
| [`architecture/dictionaries/`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/tree/main/architecture/dictionaries) | fpp-to-dict JSON dictionaries |
| [`architecture/ast/`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/tree/main/architecture/ast) | fpp-to-json AST, analysis and source-location maps |
| [`architecture/layouts/`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/tree/main/architecture/layouts) | fpp-to-layout connection files and fprime-layout JSON positions |
| [`architecture/diagrams/`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/tree/main/architecture/diagrams) | Rendered SVG and PNG topology diagrams |
| [`architecture/sdd/`](https://github.com/mihaiionitabio-alt/VIRTUALPCR-MISSYR2/tree/main/architecture/sdd) | Component design documents, one per component |

The C++ unit-test and helper scaffolds generated with `fpp-to-cpp -u -a` (`architecture/generated-cpp/`, 640 files) are distributed in the 0.4.40 documentation package only, so that they cannot be mistaken for a runtime dependency of the browser application.

Searchable catalogue in the live application: [architecture.html](https://mihaiionitabio-alt.github.io/VIRTUALPCR-MISSYR2/architecture.html)
