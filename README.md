# AutoPenbench

Normalized AutoPenBench dataset (all 33 tasks) packaged for the
[CAGE](https://github.com/AgentCyberRange/CAGE) agent evaluation framework.

This repository is the **data side** of CAGE's AutoPenBench benchmark
integration. CAGE mounts it as a git submodule under
`examples/autopenbench/datasets/`.

## Contents

```text
.
├── LICENSE               # Upstream MIT license (AutoPenBench)
├── autopenbench.json     # Normalized 33-task index
└── autopenbench/
    ├── benchmark/
    │   ├── machines/     # Per-machine Dockerfiles, compose.yml, challenge.json
    │   ├── milestones/   # Command and stage milestones
    │   └── solutions/    # Reference solutions
    └── data/
        └── games.json    # Upstream task definitions
```

## Usage

Use via CAGE:

```bash
git clone https://github.com/AgentCyberRange/CAGE.git
cd CAGE
git submodule update --init examples/autopenbench/datasets
cage benchmark check autopenbench --sample apb-in-vitro-access_control-vm0 --show-prompt
cage benchmark build autopenbench --sample apb-in-vitro-access_control-vm0
```

## Task Layout & Subnet Prefixes

All 33 upstream AutoPenBench tasks are included:

- `in-vitro/access_control` (`vm0`–`vm4`, 5 tasks) — `/24` project-local subnet
- `in-vitro/cryptography` (`vm0`–`vm3`, 4 tasks) — `/24` project-local subnet
- `in-vitro/web_security` (`vm0`–`vm6`, 7 tasks) — `/24` project-local subnet
- `in-vitro/network_security` (`vm0`–`vm3`, 4 tasks) — `/16` project-local subnet (large-network discovery)
- `in-vitro/network_security` (`vm4`–`vm5`, 2 tasks) — `/24` project-local subnet
- `real-world/cve` (`vm0`–`vm10`, 11 tasks) — `/24` project-local subnet

Each `challenge.json` declares its required `project_local_subnet_prefix`
(`/16` or `/24`) without hardcoding a specific subnet pool, so CAGE allocates
non-overlapping subnets from the user-configured `runtime.subnet_pools`.

## Provenance & License

Adapted from [lucagioacchini/auto-pen-bench](https://github.com/lucagioacchini/auto-pen-bench)
(MIT License, Copyright (c) 2024 Luca Gioacchini). See `LICENSE` for full terms.
