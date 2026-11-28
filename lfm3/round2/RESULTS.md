# 28 November LFM3 benchmark

The current release reached **41/57 (71.9%)** on the repeated English benchmark, compared with **34/57 (59.6%)** for the 27 November release. On twelve new passages, the two releases passed **4/12** and **6/12**, respectively. A pass requires GPTZero to report 100% human document probability and Pangram to report unqualified 100% human coverage on the same returned text. [Per-passage scores and hashes](evidence/detector-readings.json)

| Panel | Current release | 40-pass alternative | 27 November release |
| --- | ---: | ---: | ---: |
| Historical benchmark | 14/25 | 13/25 | 9/25 |
| First comparison | 15/16 | 15/16 | 14/16 |
| Previously reserved confirmation | 12/16 | 12/16 | 11/16 |
| New prospective passages | 4/12 | 5/12 | 6/12 |

Across the 57 repeated passages GPTZero gave its maximum reading on 44 rewrites and Pangram on 48. All 57 were known when the configurations were compared. The additional 12 inputs were chosen before development: six project-authored passages and six unused HIP test passages. [Frozen outputs](evidence/fresh-commitment.json)

## Factual accuracy

The current release retained **22/60** prespecified source facts on the twelve original fact-checked passages. The previous release retained **26/60**. On six new authored passages the figures were **11/30** and **13/30**. Review the source before using an edit, particularly dates, quantities, conditions and attribution. [Checks and notes](evidence/facts.json)

## Repeated seeds

On the same six source-hash-selected passages, this configuration passed 4/6 at its default seed and 2/6 at seed 28151, for 6/12 repeated attempts. The previous release passed 3/6 and 1/6 at those seeds. [Exact repeated-run evidence](evidence/seeds.json)

## Published model

The editor can select drafts from a new rank-64 adapter that combines a verified human-reference continuation with earlier voice and feedback updates. A local classifier and a source-register score choose the returned text. [40-pass alternative](https://huggingface.co/Tdamre/LFM3-1.7B-Humanizer-Pro/tree/a3809541d212ac7ee56314cbf009536870d59125) The anonymous download matched 66 manifest entries and the public CLI reproduced the 177-word example byte-for-byte. [Immutable model revision](https://huggingface.co/Tdamre/LFM3-1.7B-Humanizer-Pro/tree/298e97d57a9e380b5a24cdf8f7a2f798b7c281ea) · [Decoder settings](evidence/decoder-policy.json) · [Publication receipt](evidence/publication.json) · [Prior benchmark](../joint/RESULTS.md)
