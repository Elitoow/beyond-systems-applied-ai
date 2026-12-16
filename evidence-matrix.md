# Evidence matrix

| Study | Evidence type | Reported result | What it supports | Key limit |
|---|---|---|---|---|
| World Creator WC05 | Two real Claude Code runs through local stdio MCP | 46 calls; 13 recovered call errors; 424 s / 191 s; US$0.255 / US$0.257 as reported | Practical agent integration and observed persistence/memory failure modes | No raw session bundle; one run unsaved; second saved partial state and buildings did not persist |
| Ester G14 R4 | Structural sample plus documented semantic regression history | EOS 31/32; hard max 1/32; repetition 0; role leakage 0; no checkpoint selected/promoted | Separating structural compliance from semantic quality | 32 samples; semantic regressions remain; experimental model |
| PRB-01 | Procedural scene artifacts, reports, geometry and render logs | Examples: ~24 min to ~2 h; 1,351 to 11,627 objects across selected runs | AI-assisted production workflow and artifact QA | Different tasks/engines/hardware/timing; costs and blind scores missing; no ranking |
| Coastal Reality Lab P0.1 | Blender scene, source report, manifest, render stats | 1,888 objects; 1,110,450 vertices; 1,200,349 triangles; main render 118.1 s | Procedural environment production with measurable geometry and render output | DeepSeek label not independently verified; no human score; visual/method limits remain |
| Motion Lab P0.0 | 14 creative tools; 15 rendered videos; route-specific checks | One Motlab sample: 270 frames in ~9 s (~30 fps); 0 paid API calls; tokens not measurable | Technical tool QA, compatibility and failure analysis | Not an LLM competition; different settings make throughput incomparable as model quality |
| [Astra Lean](https://github.com/Elitoow/astra-lean) (complementary) | Offline unit tests + 5 real A/B inference pairs | 111 core tests pass (4 symlink skipped); 1/5 A/B win (`P09.1 AC`: −21.68% tokens, −22.88% latency), 4/5 native wins | Experimental A/B workflow & telemetry harness | Always-on MCP/plugin adds overhead; targeted local preprocessing shows promise but lacks multi-replicate statistical power |

**Evidence labels:** reported measurement means the value is in a source record; technical check is not an artistic score; subjective review is not a controlled human study; “not recovered” is scoped to reviewed records. Public version 1.0 contains summaries only, not underlying source artifacts.


