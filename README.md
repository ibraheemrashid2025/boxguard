# BoxGuard

A Python security broker and Continuous Integrity Monitor (CIM) for Model Context Protocol (MCP) tools and agent skills.

BoxGuard mediates access to configured tools, checks their integrity and behavior, applies sandbox policies, and records evidence in a verifiable audit ledger.

## Architecture

```mermaid
flowchart LR
    A[Agent / client] --> B[CIM broker]
    B --> C[Policy and integrity checks]
    C --> D[Sandboxed MCP tool or skill]
    B --> E[Redacted audit events]
    E --> F[Hash-chained ledger]
```

## Capabilities

- Tool-definition pinning, approval, quarantine and change detection.
- Filesystem and network isolation with bubblewrap and systemd resource scopes.
- Content rules for suspicious instructions and hidden characters.
- Behavioral drift scoring and lifecycle monitoring.
- Secret references and redaction of stored event data.
- SQLite evidence storage and hash-chain verification.

These are implementation capabilities; individual detection rules do not guarantee that all malicious behavior will be detected.

## Repository layout

| Path | Purpose |
| --- | --- |
| `src/cim/common/` | Configuration, schemas, integrity records, scoring and shared utilities |
| `src/cim/connections/` | Broker, transports, sandbox planning, policies and event log |
| `src/cim/mcp/` | MCP inspection, monitoring, proxy and defensive inspection utilities |
| `src/cim/skills/` | Skill inventory, execution, monitoring and integrity checks |
| `cim.toml` | Main monitor configuration |
| `connections.toml` | Public configuration defaults; no external tool connections bundled |
| `pyproject.toml` | Python package metadata and CLI entry point |

## Environment and setup

The supplied package requires Python 3.12 or newer. Full sandbox functionality requires a Linux environment with the relevant systemd and bubblewrap facilities.

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -e .
cim --help
```

Configure explicitly permitted tool connections for your own environment before starting the broker. The public connection file intentionally contains defaults only.

```bash
cim broker serve --config ./cim.toml
```

## Configuration and credentials

Keep credentials in your local environment or an untracked `.env` file. Secret configuration references use `${secret:NAME}`; never put real API keys into committed configuration.

The public repository excludes the supplied `.env`, credential-bearing demo configuration, bytecode, listener and decoy files, and the HexStrike automated-scanning setup and worker integration. Synthetic attack-pack modules and their CLI commands are also excluded. CLI wiring and generic inventory defaults are adapted for this defensive public distribution; this is a curated copy of the original project. The original archive remains unchanged.

## Provenance and validation

Prepared from the supplied BoxGuard coursework archive, containing the `cim` package (version 0.1.0). Original source identifiers are preserved. The supplied archive did not include an upstream license file; no replacement license or claim of original authorship has been added.

Publication checks cover file selection and credential exclusion. The application was not rerun during publication.
