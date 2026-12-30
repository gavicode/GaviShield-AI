# Security Policy

## Reporting a Vulnerability

If you discover a security bug or false negative bypass in `agent-mcp-guard`, please report it via GitHub Security Advisories or private contact at `contato@gavicode.com`. We answer within 14 days, fix what is confirmed and credit you if you want.

- Do not open public issues with live exploits against real user keys.
- There is no telemetry. A normal scan makes no network connection. Only `--live` talks to the servers listed in your own config, because that is what it checks; the headers of the config are never sent to another address.
