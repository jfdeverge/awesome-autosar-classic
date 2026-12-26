# Contributing

Thanks for helping make this list better. PRs are reviewed for accuracy and relevance, not volume.

## What belongs here

- **AUTOSAR Classic Platform** material: BSW stacks, RTE, OS/kernels, MCAL-adjacent tooling, ARXML tooling, diagnostics (UDS/DoIP/ODX), bus stacks used by CP ECUs, virtual ECUs, verification, and CP literature.
- Adaptive Platform or general automotive items only when they are a direct boundary of a CP workflow (for example, SOME/IP gateways between CP and AP ECUs).
- Publicly reachable links: open specifications, open-source projects with a license, and products with public documentation.

## What does not belong here

- Dead projects with no public repository or documentation, or links behind a login wall.
- Marketing pages with no technical content.
- Duplicates of an existing entry under a different name.

## Entry format

```markdown
- [Name](https://link) - Description ending with a period.
```

- One entry per line, `-` bullet, exactly one link per entry.
- Description: factual, one sentence, no superlatives, no "revolutionary" or "world-class".
- Mention the license when it materially affects reuse (GPL-2.0, Apache-2.0, commercial).
- Keep a section's entries grouped sensibly; alphabetical order is preferred where the section has no natural grouping (open source, tooling).

## Before opening a PR

1. Check the link returns `200` (or a deliberate redirect target).
2. Confirm the project/product still exists and is maintained; note archived status in the description if relevant.
3. Confirm every URL you add resolves for a logged-out browser.
4. Keep the diff focused: adding entries, fixing links, sharpening descriptions. Section changes need justification in the PR text.

## License of contributions

By contributing you agree that your contributions are released under [CC0 1.0 Universal](LICENSE).
