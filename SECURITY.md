# Security

## Supported versions

Security fixes land on `main` and in the next tagged release, on a
best-effort basis.

## Scope

In scope:

- Unsafe instructions that could cause agents to delete or expose data,
  bypass permissions, run destructive commands or exfiltrate secrets.
- Malicious bundled files.

Out of scope:

- General model mistakes.
- Vulnerabilities in third-party harnesses. Report those upstream.
- Issues in bundled Ponytail. These can also be reported upstream to
  DietrichGebert/ponytail.

## Reporting

Use GitHub private vulnerability reporting: open the Security tab and choose
"Report a vulnerability". Do not open a public issue.

Include the affected skill or file, the scenario, the impact and a suggested
fix if known. Responses are best effort, with no SLA.
