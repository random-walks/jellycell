# Security policy

## Supported versions

Security fixes go into the latest `1.x` release on PyPI. Older releases
are not patched.

## Reporting a vulnerability

Please don't open a public GitHub issue for security problems. Email the
maintainer instead, so a fix can ship before the details are public:

- **Email**: <albisburdige@protonmail.com>
- **Subject line**: `[security] jellycell: <short description>`

Include what you found, how to reproduce it, and the jellycell and
Python versions (`jellycell --version`, `python --version`).

I'll acknowledge the report, agree a disclosure timeline with you, and
ship the fix as a patch release. Credit goes in the CHANGELOG if you
want it.

## Scope notes

- `jellycell run` executes notebook code in a local Jupyter kernel. Only
  run notebooks you trust; jellycell does not sandbox them.
- `jellycell view` serves cached outputs and artifacts over HTTP. It
  binds to loopback by default and warns when you bind it to another
  host. Exposing it on a network shares everything in the project's
  cache and `artifacts/`.
