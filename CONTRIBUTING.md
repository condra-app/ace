# Contributing to ACE

Thank you for your interest in contributing to the Agentic Commerce Exchange protocol.

## How to contribute

### Reporting issues
Open a GitHub issue describing:
- The use case or gap you identified
- Which country or PSP is affected
- Proposed solution (optional)

### Proposing changes

**Non-breaking changes** (new PSPs, new country extensions, clarifications):
1. Open an issue first to discuss
2. Submit a pull request with changes to `spec/v0.1.md`
3. Update relevant schemas in `schemas/`

**Breaking changes** (modifying existing intents, changing required fields):
1. Open an RFC issue tagged `rfc`
2. RFC stays open for 30 days for community feedback
3. Requires approval from active implementors
4. Implemented in next minor version (v0.2, v0.3, etc.)

### Adding a country extension
Country extensions (`ace:ar`, `ace:br`, `ace:mx`) can be proposed by any contributor:
1. Open an issue with tag `country-extension`
2. Document the country-specific requirements (fiscal, payments, etc.)
3. Submit PR adding the extension to `spec/v0.1.md` section 11

### Adding a PSP
1. Open an issue with tag `psp`
2. Provide: PSP name, countries, type, API documentation link
3. Submit PR adding to the PSP table in `spec/v0.1.md` section 6

## Code of Conduct

Be respectful. Focus on the technical merits. We're building infrastructure for millions of Latin American merchants — keep that in mind.

## Questions?

Open an issue or reach out at hello@condra.app
