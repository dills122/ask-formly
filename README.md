# ask-formly

### Formly knowledge your coding agent can cite.

[![Source checks](https://github.com/dills122/ask-formly/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/dills122/ask-formly/actions/workflows/ci.yml)
[![Stage: release candidate](https://img.shields.io/badge/stage-release_candidate-8250df)](docs/readiness.md)
[![Knowledge: Formly 6.3.12](https://img.shields.io/badge/knowledge-Formly_6.3.12-0969da)](docs/knowledge-pipeline.md)

Ask your coding agent a question about Angular Formly and get an answer backed by version-specific evidence. This MCP server returns facts, conditions and sources. Your agent interprets them in the context of your application.

**Coverage** is limited to Formly 6.3.12 core and Material, with 192 facts across 36 documents. The server does not scan your application or know your custom components.

**Current stage:** model-free release candidate (`v0.1.0-rc.1`). A packaged installer, integrity checks and real MCP self-test have passed clean-environment testing on macOS arm64 with Python 3.14.6. Get the packaged archive and checksum from [GitHub Releases](https://github.com/dills122/ask-formly/releases). See [installation](#get-started) and [release scope](docs/releasing.md).

## What a request looks like

> In Formly, how can I hide a field without losing its model value? Explain what `resetOnHide: false` changes, including what happens to the form control.

The default model-free server accepts a plan from your agent and returns evidence through `lookup_formly`. Your agent can request more sources before answering. An optional model-backed mode handles planning internally.

See [example requests](docs/request-examples.md), [runtime modes](docs/runtime-modes.md) and [how retrieval works](docs/retrieval-guide.md).

## Get started

Choose the path that matches what you have:

| You have… | Start here |
| --- | --- |
| An alpha archive and checksum supplied by a maintainer | [Install and connect the model-free alpha](poc/contextual-kb/alpha/README.md). It includes the pinned DB and creates its own Python environment. |
| A provisioned checkout with the DB and runtime environment | [Run the development MCP](poc/contextual-kb/mcp_runtime/README.md), including the separate model-backed option. |
| A fresh Git clone | Run source checks below. **Git does not include the installed DB or model assets**, so cloning alone does not produce a running MCP. |

### Install a supplied alpha archive

The tested target is **macOS arm64 with Python 3.14.6**. The installer accepts Python 3.11+, but other Python/platform combinations remain unqualified. Initial installation requires PyPI access; the MCP itself makes no model/provider calls.

From the directory containing the archive and matching checksum, use a new scratch directory and an absolute, unused installation path:

```sh
shasum -a 256 -c ask-formly-alpha.tar.gz.sha256
mkdir ask-formly-unpack
tar -xzf ask-formly-alpha.tar.gz -C ask-formly-unpack
python3 ask-formly-unpack/ask-formly-alpha/install.py \
  --prefix /absolute/path/to/ask-formly-alpha-install
```

Stop if checksum verification fails. Use your actual archive filename if it differs. Installation verifies files, installs pinned dependencies into a fresh virtual environment, runs doctor and performs a real stdio startup/lookup check. It writes `mcp-config.json` into the installation directory.

In your agent client's MCP setup, create a **local stdio** connection using the generated **command** and **args**. Preserve the absolute paths and `-I` argument; configuration wrappers vary by client. Restart the connection and ask:

> Use ask-formly. For Formly 6.3.12 with Material, how can I hide a field without losing its model value? Explain whether its control stays registered.

A successful caller uses `lookup_formly`, follows up with discovery/fetch when needed, and cites the returned evidence. `ok` means evidence was retrieved, not that the answer is automatically complete. The [full setup guide](poc/contextual-kb/alpha/README.md) includes configuration examples, verification, troubleshooting and upgrades.

### Explore and check the source

Use Python 3.13 for the source-check workflow used by CI:

```sh
git clone https://github.com/dills122/ask-formly.git
cd ask-formly
python3.13 -m venv .venv
. .venv/bin/activate
python -m pip install 'markdown-it-py>=3,<5' 'PyYAML>=6,<7' -r poc/contextual-kb/mcp_v1/requirements-context.txt
python tools/project.py source
```

This validates source/provenance and runs compiler, packaging and scope/retrieval fixture tests without private runtime assets. It does **not** install or start the MCP. Maintainers with the pinned DB can [build an alpha archive](poc/contextual-kb/alpha/README.md#build-from-the-provisioned-repository); the existing [model-backed recovery bundle](poc/contextual-kb/packaging/README.md) serves a different purpose.

## Evidence and limits

[Caller trials](poc/contextual-kb/history/broad-192-qualification.md) and [installation checks](poc/contextual-kb/alpha/RESULTS.md) cover specific questions and environments. Other platforms and broader library coverage still need testing. See [current status](docs/current-status.md), [readiness](docs/readiness.md) and the [roadmap](docs/retrieval-guide.md#where-were-going).

## Contributing

Useful contributions include reproducible failures, clearly scoped Formly questions that expose missing coverage, and improvements to setup and documentation. Include the Formly version and UI adapter when reporting behavior. Please use synthetic examples and omit credentials, application-private data, model weights, and sealed evaluation material.

Read [CONTRIBUTING.md](CONTRIBUTING.md) for checks and [the repository policy](docs/repository-policy.md) for branches and merges. `main` uses PRs, passing source checks, and resolved conversations; no second reviewer is mandatory for this maintainer-led stage.

Original project code is licensed under [MIT](LICENSE). Formly-derived knowledge retains its [upstream MIT attribution](poc/contextual-kb/alpha/THIRD_PARTY_NOTICES.md).
