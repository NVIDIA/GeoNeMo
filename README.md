<!--
SPDX-FileCopyrightText: Copyright (c) 2026 NVIDIA CORPORATION & AFFILIATES. All rights reserved.
SPDX-License-Identifier: Apache-2.0
-->

# GeoNeMo Toolkit

**Make your agent a Geospatial Agent.**

The GeoNeMo Toolkit turns general-purpose AI agents into Geospatial Agents. It gives them
the skills, knowledge, tools and agent designs to understand and act on geospatial data.
Compute-heavy workloads run on NVIDIA GPUs, so Geospatial Agents answer with low latency
and work at scale.

<p>
  <a href="https://nvidia.github.io/GeoNeMo/"><img src="docs/_static/buttons/documentation.svg" height="36" alt="Documentation"></a>
  <a href="https://nvidia.github.io/GeoNeMo/get-started/index.html"><img src="docs/_static/buttons/get-started.svg" height="36" alt="Get started"></a>
  <a href="https://nvidia.github.io/GeoNeMo/get-started/similar-chips.html"><img src="docs/_static/buttons/tutorial.svg" height="36" alt="Tutorial"></a>
  <a href="https://nvidia.github.io/GeoNeMo/architecture/index.html"><img src="docs/_static/buttons/architecture.svg" height="36" alt="Architecture"></a>
  <a href="https://nvidia.github.io/GeoNeMo/roadmap.html"><img src="docs/_static/buttons/roadmap.svg" height="36" alt="Roadmap"></a>
</p>

<p align="center">
  <a href="https://nvidia.github.io/GeoNeMo/use/gkb.html"><img src="docs/_static/screenshots/console-gkb-map.png" width="49%" alt="The Agent Console's GKB map: the footprints of findings over the San Francisco Bay Area, colored by the agent that produced them"></a>
  <a href="https://nvidia.github.io/GeoNeMo/architecture/orchestration.html"><img src="docs/_static/screenshots/console-agent-definitions.png" width="49%" alt="The Agent Console's agent definitions page, listing the vessel observer, fusion analyst and report generator definitions with their skills and tools"></a>
</p>

<p align="center">
  <sub>The Agent Console, the reference application. Left: findings in the Geospatial Knowledge Base
  over the San Francisco Bay Area, colored by the agent that produced them (sample data).
  Right: the agent definitions that ship with the Toolkit, ready to launch.</sub>
</p>

## What your agent gets

| It provides | What that is |
|---|---|
| **Skills** | Procedures that teach an agent to navigate large data corpora with complex analytical tools, loaded over MCP |
| **Knowledge** | A catalog with spatial and temporal search, map layers, georeferenced media and retrieval over embeddings. Agents collaborate through the Geospatial Knowledge Base (GKB): each publishes findings with evidence, and others read them and are notified of changes |
| **Tools** | GPU-accelerated tool runs as durable jobs, with admission and GPU time sharing across agents |
| **Agent designs** | A reference agent service on NeMo Platform, example agents, agent templates and the Agent Console |

Packs add sensors and models: Sentinel, Maritime (vessel detection), Clay and Nemotron.
Every call is limited by the caller's scopes, and agents never reach the stores behind the
API.

## From raw imagery to an answer

> This chip shows a ship. Which chips of these scenes look most like it? Record the answer as a finding.

| 1. Raw imagery | 2. Retrieval over embeddings |
|:---:|:---:|
| <a href="https://nvidia.github.io/GeoNeMo/get-started/similar-chips.html"><img src="docs/_static/screenshots/similar-chips-port.jpg" width="280" alt="The harbor of Los Angeles and Long Beach on 4 October 2026, with one example chip outlined"></a> | <a href="https://nvidia.github.io/GeoNeMo/get-started/similar-chips.html"><img src="docs/_static/screenshots/similar-chips-matches.png" width="386" alt="The example chip and the fourteen chips most similar to it, each showing ships on other days"></a> |
| Five days of public Sentinel-2 scenes of the ports of Los Angeles and Long Beach. One chip, outlined, shows a ship. | The GPU embeds every chip of the harbor. The agent asks over MCP for the chips most like the example, and gets ships on other days. |

The agent records the answer as a finding in the GKB, with the chips as evidence. This is
the tutorial, [Find ships off a port](https://nvidia.github.io/GeoNeMo/get-started/similar-chips.html), and it runs
on one NVIDIA GPU. Contains modified Copernicus Sentinel data 2026.

## Connect to it

| Interface | Use it when | Guide |
|---|---|---|
| MCP server | An agent harness such as Codex, Cursor or Claude Code calls tools | [MCP](https://nvidia.github.io/GeoNeMo/use/mcp.html) |
| Skills | An agent needs the reviewed procedures for those tools | [Skills](https://nvidia.github.io/GeoNeMo/use/skills.html) |
| Python client (`geonemo-client`) | You write Python; includes offline fakes | [Python client](https://nvidia.github.io/GeoNeMo/use/python-client.html) |
| REST API (`/v1`) | Your client is not Python, or you want the contract directly | [REST](https://nvidia.github.io/GeoNeMo/use/rest.html) |

## Get started

Start with the tutorial, [Find ships off a port](https://nvidia.github.io/GeoNeMo/get-started/similar-chips.html).
It starts from a fresh clone and holds every setup command.

It needs an NVIDIA GPU with a CUDA 13 driver, Docker with the NVIDIA Container Toolkit,
and read access to the cuGeo repository.
[Requirements](https://nvidia.github.io/GeoNeMo/get-started/requirements.html) lists what
each step needs.

Then pick a guide by goal:

| Goal | Guide |
|---|---|
| Call the REST API, connect an MCP harness, or use the Python client | [Use the Toolkit](https://nvidia.github.io/GeoNeMo/use/index.html) |
| Run, configure and secure the server | [Deploy](https://nvidia.github.io/GeoNeMo/deploy/index.html) |
| Write a pack, an MCP tool family, a skill or an agent | [Extend](https://nvidia.github.io/GeoNeMo/extend/index.html) |
| Look up a route, tool, setting or CLI command | [Reference](https://nvidia.github.io/GeoNeMo/reference/index.html) |

## How it fits together

Applications and agents sit on open APIs. The Toolkit serves knowledge, tools and skills;
packs plug in below it, and the reference agent orchestration runs beside it. The
reference parts are a working baseline to customize or replace.

<img src="docs/diagrams/overview-dark.svg" width="100%" alt="GeoNeMo Toolkit overview: applications on top, the Toolkit and the agent orchestration side by side, each with its own API, and packs below the Toolkit">

## Repository

| Folder | Holds |
|---|---|
| `core/`, `knowledge/`, `tools/` | The server (`geonemo-server`); the MCP server is in `core/mcp/` |
| `packs/` | The optional packs: `clay`, `maritime`, `nemotron`, `sentinel` |
| `skills/` | The skills catalog |
| `reference/orchestration/` | The reference agent service, NeMo agent releases and agent templates |
| `reference/application/` | The reference Agent Console and Monitoring |
| `contracts/` | The typed client, the OpenAPI documents and the schemas |
| `deploy/` | Compose files, images, configuration and the local development stack |
| `docs/` | The documentation site; [build it locally](docs/contribute/docs.md) |

## Contributing and security

See [CONTRIBUTING.md](CONTRIBUTING.md). Report security vulnerabilities as described in [SECURITY.md](SECURITY.md).

## License

Licensed under the [Apache License 2.0](LICENSE); see also [NOTICE](NOTICE). [LICENSING.md](LICENSING.md) lists the licenses and notices of vendored third-party material.
