## OmniNomad LLC

Production systems with AI in the loop, built with the discipline to prove it: tests, evals,
security scanning and CI gates on everything that ships.

### Current public work

| Project | What it proves |
|---|---|
| [aws-secops-lab](https://github.com/OmniNomadLLC/aws-secops-lab) | Event-driven AWS security detection: Terraform IaC, Python detection Lambda, five live-proven rules (public bucket flagged in 10 s, world-open SSH in 3 s), least-privilege IAM throughout, tfsec/checkov/pytest CI |
| [aws-audit-mcp](https://github.com/OmniNomadLLC/aws-audit-mcp) | Read-only AWS security audits as MCP tools for AI agents: 11 tools, 127 tests, contract evals, machine-enforced read-only guarantee, on PyPI via trusted publishing (`pip install aws-audit-mcp`) |

The two are siblings: the lab detects changes in seconds, the MCP server audits state on
demand. Same audit domains, two architectures.

### How this work is built

AI-assisted, honestly and safely: every change passes the full test suite, security scanners
and CI before it lands, and every claim in a README is verified by a pipeline rather than
asserted. Contributions upstream where our own work hits gaps (see
[getmoto/moto#10214](https://github.com/getmoto/moto/pull/10214)).
