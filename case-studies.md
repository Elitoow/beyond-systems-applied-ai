# Applied AI & Agent Evaluation — case studies

## World Creator — Real MCP Agent Evaluation

**Problem.** Procedural-world authoring needs a reliable command boundary before an AI agent can make useful edits. A tool-call log alone does not show whether the requested world survives save and reload.

**Work.** I configured a local stdio MCP server for World Creator and evaluated two real Claude Code runs against one bounded Brazilian-city task. The server exposed 12 compact MCP tools; the agent did not receive shell, filesystem, browser or web tools.

**Evidence.** The two runs made 22 and 24 MCP calls (46 total), reported 7 and 6 recovered call errors, and took 424 s and 191 s. Reported costs were US$0.255 and US$0.257. The first run did not save after browser memory reached a reported 7,738 MB and the backend was lost. The second saved a project, but only one terrain capture was produced before buildings were generated. The saved city data included roads, zones, 102 lots and vegetation points, while only 1/102 buildings was ready; 53 were pending and 48 had no plan. Buildings returned to pending after reopening.

**Limits.** These are two runs of one model, client and task. Costs and token telemetry are report-derived, not independently reconciled. The raw session bundle was not recovered. The artistic rubric is blank. The city is not complete, and the result is partial persistence evidence rather than successful city generation.

## Ester — LLM Evaluation & Semantic Regression

**Problem.** Structural correctness and clean stopping do not guarantee that a conversational model understood and completed a task.

**Work.** Ester's public research separates structural checks, conversational/semantic evaluation and provenance. The documented history preserves both gains and regressions across training and prompting iterations.

**Evidence.** In G14 R4, EOS was recorded in 31/32 samples (96.875%), hard maximum in 1/32, with zero structural repetition and zero role leakage. The same record lists unresolved out-of-context replies, under-answering, task coverage, technical explanation, self-reference, duplication and an E29 loop. Checkpoint selection: none. Promotion: no.

**Limits.** This is a 32-sample record, not broad validation. Semantic quality remains the blocker. Ester is experimental research, not a stable model. Public sources: [evaluation methodology](https://github.com/Elitoow/ester/blob/master/docs/evaluation.md), [research history](https://github.com/Elitoow/ester/blob/master/docs/research-history.md), [current frontier](https://github.com/Elitoow/ester/blob/master/docs/current-frontier.md).

## PRB-01 — Exploratory AI-Assisted 3D Production

**Problem.** Procedural scene generation is a useful applied task for comparing how agent workflows produce and validate 3D artifacts, but scene quality and execution conditions vary.

**Work.** I organized and reviewed model/agent-labeled production records for Brazilian coastal streets and environments. The recovered artifacts include scripts, Blender scenes, renders, geometry statistics and run reports. Examples include GPT-6/Codex Desktop (~68 min; Eevee Next), Claude Haiku 5.5 (~24 min; Cycles OptiX), Iceman Free (72 min; Eevee) and Nemotron 3.5 (~2 h; Cycles OptiX).

**Evidence.** Reported scenes range from 1,351 objects/~98,904 triangles (Nemotron) to 11,627 objects/~215,088 base triangles (GPT-6). Outputs include real 1920×1080 renders and, for some runs, Blender/GLB validation.

**Limits.** Tasks, Blender versions, render engines, hardware constraints and time accounting differ. Exact shared prompt versions, cost/token records and comparable blind human ratings were not recovered. Some participant labels are self-reported or map to shared folders. These are exploratory production case studies, not a scientific leaderboard; no ranking is supported.

## Coastal Reality Lab — Procedural Environment Generation

**Problem.** A coastal environment needs measurable geometry and render evidence before it can be described as a generated scene rather than an illustration.

**Work.** The recovered P0.1 Blender delivery builds a fictional 300 m avenue with street buildings, background towers, road elements, vegetation, vehicles, people, beach and ocean using procedural geometry and materials.

**Evidence.** The report records 1,888 objects, 1,884 mesh objects, 1,110,450 vertices, 1,200,349 triangles and 166 materials. The 1920×1080 main render took a reported 118.1 s at 160 samples; a second 1920×1080 view took 70.3 s at 96 samples.

**Limits.** The original report does not name the model. “DeepSeek V4.1 Flash” appears only as an audit-package participant label and is not independently established. No human score is documented. The report acknowledges repeated/simplified forms, shallow interiors, an idealized mosaic, limited people/vehicles and no testing on other renderers or GPUs. Do not claim photorealism.

## Motion Lab — Technical Tool Evaluation

**Problem.** Creative coding tools can render valid media while violating timing, audio, layout, resource or licensing expectations.

**Work.** P0.0 qualified 14 creative/video tools using their available authoring and render paths. I reviewed source clones, rendered outputs, recorded per-run timing and system observations, and documented compatibility, rights and failures.

**Evidence.** The recovered records contain 15 rendered videos. One Motlab route rendered 270 frames in about 9 s (~30 fps) using WebCodecs/NVENC. Other samples ranged roughly 1.0–19.6 fps under differing frame counts, resolutions and encode paths. Paid API use was zero; token use was not measurable in the harness.

**Limits.** This was tool/pipeline qualification, not a comparison of 14 LLMs. No unified quality score or blind panel is documented. Negative findings included missing or private sample dependencies, stalled long renders, and a 24 fps brief delivered at 30 fps. Throughput values are route-specific, not model scores.

## Complementary experiment — Astra Lean

[Astra Lean](https://github.com/Elitoow/astra-lean) (`v0.9.0-alpha.1`) is an experimental local-first LLM workflow utility and A/B evaluation harness. Across 5 valid real-inference A/B pairs against GPT-6.3 Astra Medium, Codex Native won 4/5 pairs (always-on MCP/plugin context added token and latency overhead), while targeted local preprocessing (`P09.1 AC`) reduced total tokens by **21.68%** and duration by **22.88%** at identical 10/10 quality. No universal token or quota savings are claimed. It is not one of the five primary studies.
