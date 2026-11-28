# Humanizer Pro

Humanizer Pro is a local English copy editor built on LiquidAI’s LFM3-1.7B-Base. The current release reached **39/57 (68.4%)** on the repeated English benchmark, compared with **34/57 (59.6%)** for the 27 November release. [Verified model](https://huggingface.co/Tdamre/LFM3-1.7B-Humanizer-Pro/tree/e1c9ba1f687b8c914e32b667f747e3e463e0989d) · [Full evaluation](lfm3/round2/RESULTS.md)

## Run the published editor

Use a CUDA-enabled Python 3.12 environment. The commands below use the exact measured revision.

```sh
python -m pip install huggingface_hub
hf download Tdamre/LFM3-1.7B-Humanizer-Pro --revision e1c9ba1f687b8c914e32b667f747e3e463e0989d --local-dir humanizer-model
cd humanizer-model
python -m pip install -r requirements.txt
python humanize.py example-input.txt --output rewrite.txt
```

Use a UTF-8 English file of 100–3,500 words and choose a new output filename. The first run downloads the pinned base model and classifier dependencies. To sample another edit, add `--seed 28151`. [Model card](https://huggingface.co/Tdamre/LFM3-1.7B-Humanizer-Pro/tree/e1c9ba1f687b8c914e32b667f747e3e463e0989d)

## Benchmark results

A pass requires GPTZero to report 100% human document probability and Pangram to report unqualified 100% human coverage on the same returned text. The three LFM3 generator adapters come from the previous release. The improvement in this configuration comes from its local selection of the returned rewrite.

| Panel | Current release | Previous release |
| --- | ---: | ---: |
| Historical benchmark | 13/25 | 9/25 |
| First comparison | 14/16 | 14/16 |
| Previously reserved confirmation | 12/16 | 11/16 |

**Factual accuracy.** The current release retained **23/60** prespecified source facts on the twelve original fact-checked passages. The previous release retained **26/60**. [Fact checks](lfm3/round2/evidence/facts.json) · [Previous three-seed benchmark](lfm3/joint/RESULTS.md)

## Earlier releases

- **Fidelity and Minimal.** The original comparison evaluated eight LFM3 fine-tunes on eight procedural notices. Minimal retained all 64 checked facts and made three of six requested edits. The original Fidelity release includes a standalone BF16 model and its adapter. [Eight-model comparison](lfm3/comparison/RESULTS.md) · [Original training method](lfm3/README.md)
- **V2-R2.** This rank-32 adapter ran two editing passes. On the archived bus notice, Pangram reported 100% human and GPTZero reported 100% AI. [Nine archived cases](lfm3/evidence/prior-v2-evaluation.json) · [V2-R2 model](https://huggingface.co/Tdamre/LFM3-1.7B-Humanizer-Pro-V2-R2/tree/e54c8c4a107115b426490336c51c2396ad0e6188)

The repository code uses Apache 2.0. The published model weights use the LFM Open License v1.0. [Code license](LICENSE) · [Model license](https://huggingface.co/Tdamre/LFM3-1.7B-Humanizer-Pro/blob/2cde52c70bd4e10d48cd66048828facb92560db5/LICENSE)
