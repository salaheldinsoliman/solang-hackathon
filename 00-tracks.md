# Solang × Soroban Sprint: Tracks

Dec 17–31, 2026 · Online · $500 prize pool

You can enter any number of tracks. All accepted work counts towards one leaderboard.

## 1. Crash Hunt (fix)

Fix a compiler crash from the Sorobench list. Either reject the code with a clear compile error in `sema`, or implement the feature on Soroban.

- **Accepted when:** your PR is merged with a regression test in `tests/soroban_testcases/`, and it lists the Sorobench files it fixes.
- **Suits:** Rust developers, compiler students.

| Item | Bounty (USD) | Cap |
| --- | --- | --- |
| Miscompile fixed (wrong result, no crash) | 25 | — |
| Feature implemented that turns Sorobench files to PASS | 15 + 1 per file beyond the first | 40 per PR |
| Crash turned into a clear compile error, with test | 10 | — |
| `good first issue` merged | 5 | 2 per person |

## 2. Bug Finding (report)

Find a new crash or wrong-result bug on the Soroban target: by hand, with the [fuzzer](https://github.com/salaheldinsoliman/fuzzer), or with [antlion](https://github.com/aryanbaranwal001/antlion).

- **Accepted when:** a maintainer confirms the issue is new and reproducible, with a reproduction under 30 lines of Solidity.
- **Suits:** Solidity developers, security researchers.

| Item | Bounty (USD) | Cap |
| --- | --- | --- |
| New miscompile reported | 10 | 30 per person for this track |
| New crash reported | 3 | 30 per person for this track |

## 3. Build & Teach

Port a Soroban example to Solidity, or write a tutorial, blog post or video. Arabic and English are both welcome.

- **Accepted when:** your example is merged into `examples/soroban/`, or your content is published and linked in the sprint issue.
- **Suits:** EVM developers, educators.

| Item | Bounty (USD) | Cap |
| --- | --- | --- |
| Video tutorial published (≥ 10 min) | 20 | 1 per person |
| Blog post or written tutorial published | 15 | 2 per person |
| Soroban example ported and merged | 15 | 2 per person |
