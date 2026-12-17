# Security

This repository holds AppScend's agent files (skills, commands, manifests and MCP server addresses), not the code of the service. Vulnerabilities in either belong to AppScend.

## Reporting a vulnerability

Email support@appscend.ai with "Security" in the subject, and please don't open a public issue. Say what you found, where, and how to reproduce it. We confirm we've received it, keep you posted while we fix it, and credit you if you'd like.

## What's in scope

- The MCP server at api.appscend.ai and its sign-in (OAuth).
- The `npx appscend` CLI and what it does on a Mac.
- These files: an instruction in a skill or command that could make an agent do something the developer didn't ask for.
