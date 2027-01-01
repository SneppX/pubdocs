# SneppX Public Documentation

Public-facing documentation for SneppX users, developers, and integration partners. Owns product guides, API references, SDK documentation, tutorials, onboarding, examples, release notes, and public troubleshooting content. Publish only reviewed information suitable for public release; never copy private internal docs, secrets, customer data, or unapproved security details. No GitHub Actions or CI/CD workflows.

## Repository boundaries

- Shared API, identity, tenant authorization, persistence, and authoritative business rules: [SneppX/backend](https://github.com/SneppX/backend).
- Main public company website: [SneppX/SneppXOS](https://github.com/SneppX/SneppXOS).
- Public documentation: [SneppX/pubdocs](https://github.com/SneppX/pubdocs).
- Private internal documentation: [SneppX/Documentation](https://github.com/SneppX/Documentation).

## Engineering rules

- Keep this repository focused on its assigned responsibility.
- Inspect existing code and architecture before adding or moving files.
- Prefer simple, typed, testable, secure implementations and minimal dependencies.
- Do not add empty placeholder modules or speculative abstractions.
- Add tests and update documentation with every meaningful implementation change.
- Commit meaningful, cohesive changes directly to `main` when authorized.
- Do not add GitHub Actions, workflow files, or CI/CD automation. Use local verification tooling.
- Never commit secrets, tokens, customer data, or local environment files.

## Status

Repository responsibility is established. Implementation status must be reflected by actual code and tests; this README is not a claim that product functionality is already implemented.
