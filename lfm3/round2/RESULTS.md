# 28 November LFM3 benchmark

The current release reached **39/57 (68.4%)** on the repeated English benchmark, compared with **34/57 (59.6%)** for the 27 November release. A pass requires GPTZero to report 100% human document probability and Pangram to report unqualified 100% human coverage on the same returned text. [Per-passage scores and hashes](evidence/detector-readings.json)

| Panel | Current release | Previous release |
| --- | ---: | ---: |
| Historical benchmark | 13/25 | 9/25 |
| First comparison | 14/16 | 14/16 |
| Previously reserved confirmation | 12/16 | 11/16 |

Across the 57 repeated passages GPTZero gave its maximum reading on 42 rewrites and Pangram on 47. All 57 were known when the configurations were compared. A separate prospective comparison was prepared.

## Factual accuracy

The current release retained **23/60** prespecified source facts on the twelve original fact-checked passages. The previous release retained **26/60**. Review the source before using an edit, particularly dates, quantities, conditions and attribution. [Checks and notes](evidence/facts.json)

## Published model

The three LFM3 generator adapters come from the previous release. The improvement in this configuration comes from its local selection of the returned rewrite. The anonymous download matched 50 manifest entries and the public CLI reproduced the 198-word example byte-for-byte. [Immutable model revision](https://huggingface.co/Tdamre/LFM3-1.7B-Humanizer-Pro/tree/e1c9ba1f687b8c914e32b667f747e3e463e0989d) · [Decoder settings](evidence/decoder-policy.json) · [Publication receipt](evidence/publication.json) · [Prior benchmark](../joint/RESULTS.md)
