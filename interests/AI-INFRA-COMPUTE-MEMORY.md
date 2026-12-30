# AI Infrastructure, Compute & Memory — Interest Deep Dive
*Public build log · sanitised · updated 2026-12-29*

## Why it matters
AI progress is now a physical-layer story. Models improve in software, but who can train and serve them is decided by accelerators, high-bandwidth memory (HBM), advanced packaging, interconnect, data centres, and electricity. Understanding that stack explains product capability, cost per token, and where value accrues — and it is the same lens I apply to agent infrastructure: orchestration, memory, runbooks, observability.

## Current state of the field (Dec 2026)
- **Capex at telecom-buildout scale.** Combined hyperscaler capital expenditure is reported around $660–725B in 2026, with binding constraints shifting from chips to power, packaging, and grid interconnects; transformer lead times stretch past three years ([Eye of the Storm](https://eyeofthestorm.dev/posts/ai-physical-layer)).
- **Memory is the inference bottleneck.** Generating each token streams model weights from memory; HBM bandwidth has roughly doubled per generation (HBM3 ~3.35 TB/s on H100, HBM3e up to ~8 TB/s on B200, HBM4 far higher on next-gen parts), and memory bandwidth — not raw FLOPs — limits inference speed ([Eye of the Storm](https://eyeofthestorm.dev/posts/ai-physical-layer)).
- **HBM binds first, then power.** A Nov 2026 supply-chain synthesis ranks HBM/server DRAM as the tightest constraint through 2027, CoWoS packaging easing, and power/grid access becoming the top constraint in 2028; the three major memory makers confirmed 2027 shortage in autumn 2026 statements ([VLSI.kr](https://www.vlsi.kr/en/ai-compute-bottleneck-shift-2028-en/)).
- **The unit of compute is the rack.** GPU count and pooled HBM per rack are scaling several-fold per generation, redrawing power, cooling, and interconnect design; HBM is roughly 35–40% of AI-server bill-of-materials cost ([Wing VC](https://www.wing.vc/content/the-structural-bottlenecks-in-the-ai-data-center-supply-chain)).
- **Agent infrastructure mirrors SRE.** The 2026 production pattern is multi-agent orchestration — specialised agents coordinated by a supervisor, humans approving judgment calls — with runbooks as versioned, structured markdown and operational memory persisting across team changes ([AI Engineering from Scratch](https://aiengineeringfromscratch.com/learn/infrastructure-and-production/sre-for-ai)). Production agent stacks separate compute/orchestration, model serving, storage/memory, networking, and observability ([Null Session Intelligence](https://nullsessionintelligence.com/blog/en/infrastructure-ai-agent-deployments.html)).

## What my AI-Infra lead agent tracks weekly
1. **Bottleneck rotation:** HBM pricing/supply, CoWoS capacity, transformer/grid queues, rack power density.
2. **Accelerator roadmap:** per-GPU HBM capacity/bandwidth, interconnect (scale-up vs scale-out, copper vs optics), cost per token.
3. **Capex & capacity:** hyperscaler spend, announced vs energised GW, delay rates.
4. **Agent infra:** orchestration patterns, memory systems (structured vs vector), evals, approval gates, runbook-as-code.
5. **Synthesis:** one-page weekly note — what changed, what it means, what to watch; filed to the second brain with dated claims.

## Key questions
- When does power fully replace memory as the binding constraint, and who owns energised capacity?
- Does HBM4/HBM4E supply or custom silicon (ASICs) break the current concentration?
- How fast does inference cost fall, and what agent workloads become economical at each step?
- What is the durable moat in agent infrastructure: memory, evals, distribution, or trust/approvals?

## Watchlist themes
HBM & advanced packaging · power/grid equipment · liquid cooling · optical interconnect · custom accelerators · agent memory/evals/observability · cost-per-token curves.

*Education and build-in-public notes only; not investment advice.*
