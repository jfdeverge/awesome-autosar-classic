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
- The same URL listed in more than one section. A project that fits several areas belongs under the one where a reader would look for it; the description should mention the other aspects. Repeating a link across sections inflates the list without adding information and breaks a reader's trust in the count.

## Entry format

```markdown
- [Name](https://link) - Description ending with a period.
```

- One entry per line, `-` bullet, exactly one link per entry.
- Each URL appears exactly once in the whole list. CI does not enforce this yet; reviewers do.
- Description: factual, one sentence, no superlatives, no "revolutionary" or "world-class".
- Mention the license when it materially affects reuse (GPL-2.0, Apache-2.0, commercial).
- Keep a section's entries grouped sensibly; alphabetical order is preferred where the section has no natural grouping (open source, tooling).

## Before opening a PR

1. Check the link returns `200` (or a deliberate redirect target).
2. Confirm the project/product still exists and is maintained; note archived status in the description if relevant.
3. Keep the diff focused: adding entries, fixing links, sharpening descriptions. Section changes need justification in the PR text.

## Link check

Every PR and push to `main` runs the [Links workflow](.github/workflows/links.yml), which uses [lychee](https://github.com/lycheeverse/lychee) to check every URL and every in-document anchor. The build fails when a link is broken, so fix it before requesting review.

Run the same check locally:

```sh
lychee --config lychee.toml README.md CONTRIBUTING.md
```

`lychee.toml` holds the shared settings. If a site blocks all automated clients — it answers the same 401/403/503 or times out for a URL that cannot exist — add it to `exclude` with a comment naming the observed behaviour, and confirm the link by hand.

## License of contributions

By contributing you agree that your contributions are released under [CC0 1.0 Universal](LICENSE).
