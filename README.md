# Humanizer Pro

Humanizer Pro is a local English copy editor built on LiquidAI’s LFM3-1.7B-Base. The current release reached **41/57 (71.9%)** on the repeated English benchmark, compared with **34/57 (59.6%)** for the 27 November release. On twelve new passages, the two releases passed **4/12** and **6/12**, respectively. [Verified model](https://huggingface.co/Tdamre/LFM3-1.7B-Humanizer-Pro/tree/298e97d57a9e380b5a24cdf8f7a2f798b7c281ea) · [Full evaluation](lfm3/round2/RESULTS.md)

## Run the published editor

Use a CUDA-enabled Python 3.12 environment. The commands below use the exact measured revision.

```sh
python -m pip install huggingface_hub
hf download Tdamre/LFM3-1.7B-Humanizer-Pro --revision 298e97d57a9e380b5a24cdf8f7a2f798b7c281ea --local-dir humanizer-model
cd humanizer-model
python -m pip install -r requirements.txt
python humanize.py example-input.txt --output rewrite.txt
```

Use a UTF-8 English file of 100–3,500 words and choose a new output filename. The first run downloads the pinned base model and classifier dependencies. To sample another edit, add `--seed 28151`. [Model card](https://huggingface.co/Tdamre/LFM3-1.7B-Humanizer-Pro/tree/298e97d57a9e380b5a24cdf8f7a2f798b7c281ea)

## Benchmark results

A pass requires GPTZero to report 100% human document probability and Pangram to report unqualified 100% human coverage on the same returned text. The editor can select drafts from a new rank-64 adapter that combines a verified human-reference continuation with earlier voice and feedback updates. A local classifier and a source-register score choose the returned text. [40-pass alternative](https://huggingface.co/Tdamre/LFM3-1.7B-Humanizer-Pro/tree/a3809541d212ac7ee56314cbf009536870d59125)

| Panel | Current release | 40-pass alternative | 27 November release |
| --- | ---: | ---: | ---: |
| Historical benchmark | 14/25 | 13/25 | 9/25 |
| First comparison | 15/16 | 15/16 | 14/16 |
| Previously reserved confirmation | 12/16 | 12/16 | 11/16 |
| New prospective passages | 4/12 | 5/12 | 6/12 |

**Repeated runs.** On the same six source-hash-selected passages, this configuration passed 4/6 at its default seed and 2/6 at seed 28151, for 6/12 repeated attempts. The previous release passed 3/6 and 1/6 at those seeds. [Per-seed results](lfm3/round2/evidence/seeds.json)

**Factual accuracy.** The current release retained **22/60** prespecified source facts on the twelve original fact-checked passages. The previous release retained **26/60**. On six new authored passages the figures were **11/30** and **13/30**. [Fact checks](lfm3/round2/evidence/facts.json) · [Previous three-seed benchmark](lfm3/joint/RESULTS.md)

## Earlier releases

- **Fidelity and Minimal.** The original comparison evaluated eight LFM3 fine-tunes on eight procedural notices. Minimal retained all 64 checked facts and made three of six requested edits. The original Fidelity release includes a standalone BF16 model and its adapter. [Eight-model comparison](lfm3/comparison/RESULTS.md) · [Original training method](lfm3/README.md)
- **V2-R2.** This rank-32 adapter ran two editing passes. On the archived bus notice, Pangram reported 100% human and GPTZero reported 100% AI. [Nine archived cases](lfm3/evidence/prior-v2-evaluation.json) · [V2-R2 model](https://huggingface.co/Tdamre/LFM3-1.7B-Humanizer-Pro-V2-R2/tree/e54c8c4a107115b426490336c51c2396ad0e6188)

The repository code uses Apache 2.0. The published model weights use the LFM Open License v1.0. [Code license](LICENSE) · [Model license](https://huggingface.co/Tdamre/LFM3-1.7B-Humanizer-Pro/blob/2cde52c70bd4e10d48cd66048828facb92560db5/LICENSE)
