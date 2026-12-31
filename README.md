> **New article:** [Running Qwen4 from UDS7 on a 16 GB GPU](https://threadcore.de/udisco/publicity/running-qwen4-from-uds7-16-gb-gpu.html)
> 26 December 2026, by Mathias Hinkel, CIER: an optional ring buffer cuts the loader's peak working set by 89.5 % and keeps 93.1 % of the
> generation speed. What that saves, and what it does not. ThreadCore's own measurements on one machine.

<!-- -->

> **Article:** [Can AI model weights be compressed without losing information?](https://buildforpeople.dev/articles/compress-ai-model-weights-without-losing-information)  
> Guest post on BuildForPeople (24 December 2026) by Mathias Hinkel, CIER, developer of UDiSCo: what lossless compression of model weights
> really saves, and how to check a copy byte by byte. The benchmark figures are ThreadCore's own measurements.

# Mathias Hinkel, CIER

**Founder & Head of Research, ThreadCore**<br>
Principal Researcher in Computational Information Efficiency Science (CIES)<br>
Computational Information Efficiency Researcher (CIER)

*Lossless Compression · Artificial Intelligence · Computational Efficiency*

<img src="https://threadcore.de/images/icon.png" alt="ThreadCore logo" width="96" align="right">

[![Website](https://img.shields.io/badge/web-threadcore.de-1f2937)](https://threadcore.de) <!-- werte:marke -->
[![UDiSCo](https://img.shields.io/badge/UDiSCo-1.47.2-2563eb)](https://threadcore.de/udisco/)
[![uds7-model-loader](https://img.shields.io/badge/uds7--model--loader-0.6.0-0891b2)](https://github.com/mathiasprhinkel-svg/uds7-model-loader) <!-- /werte:marke -->
<!-- werte:sdkbadge -->
[![KAIZEN SDK](https://img.shields.io/badge/KAIZEN_SDK-0.7.0-0f766e)](https://threadcore.de/kaizen/)
<!-- /werte:sdkbadge -->
[![Location](https://img.shields.io/badge/based_in-Germany-4b5563)](https://threadcore.de)

I am the CEO of **ThreadCore** in Germany. ThreadCore builds local, verifiable software:
lossless data and model storage that explains itself, a programming language for machines, and **ZENITH**, the system
in which our digital entity **Kai ZENITH** is being raised. Every capability has to be measured before we claim it, and
our numbers say when they were measured.

*German version: [README.de.md](README.de.md)*

<!-- werte:kopf -->
[![UDiSCo 1.47.2: UDS7 against the best-known packers, places in the unofficial world ranking](assets/udisco-en.jpg)](https://threadcore.de/udisco/)

[![UDS7 Model Loader 0.6.0: local AI, optimised inference](assets/uds7-model-loader-en.jpg)](https://github.com/mathiasprhinkel-svg/uds7-model-loader)
<!-- /werte:kopf -->

---

## Projects

| Project | What it is | Status |
|---|---|---|
| **UDiSCo** | Lossless, structure-aware compression with the UDS7 file format | **released**, tool for Windows and Linux |
| **KAIZEN** | Programming language for machines: programs as KIZ bitcode, checked on a reference VM, translated to the target | **released**, SDK under Apache-2.0 |
| **uds7-model-loader** | Converts language models losslessly to UDS7 and runs them straight from the archives | **released** under Apache-2.0 |
| **ZENITH / Kai ZENITH** | Local, owner-controlled system with an auditable capability ledger; home of the digital entity Kai ZENITH | in development, not yet released |
| **H2I** | Research programme: how to influence a running inference without changing the trained weights | [research programme](https://github.com/mathiasprhinkel-svg/h2i), first pilots measured (25./26.12.2026) |
| **L2I** | Language to Intelligence: how the structure of a language affects thinking, software development and AI | [article and planned experiment](https://github.com/mathiasprhinkel-svg/l2i) (German) |
| **Arcade** | Browser games built with our own tool chain (InfernoRally, Terp Reactor Defense Protocol, BudCatcher BudStorm Drop Control) | **playable** at threadcore.de/arcade/ |

### UDiSCo: Universal Digital Data Structure Compiler
*(German: Universeller Daten- und Informations-Strukturkompressor)*

UDiSCo analyses the structure of data, picks reversible transformations for it and writes a **UDS7** archive (Universal
Data Structure with 7 structure layers). Every archive carries its own recipe, so a size difference can be explained.
Unpacking needs no learned model, only the recipe and the codec.

- **19 of 22** real test corpora smaller than an lzma bundle, **21 of 22** smaller than bz2 (benchmark of 05.11.2026, full container included)
- **22 of 22** round trips bit-exact, checked by hash and by an independently written second decoder (05.11.2026)
- best gain against lzma: **+49.1 %** on structured NDJSON telemetry (05.11.2026)
- BF16 model weights with the read-time profile: **66.9 %** of raw size, read at **1,020 MB/s** with 8 threads, bit-identical (25.11.2026)
<!-- werte:udisco -->
- on a mixed everyday sample **34 %** smaller than ZIP and **20 %** smaller than xz / 7-Zip (UDS7 1.47.1 (27.12.2026))
- **6× 1st place of 31–32** and **1× place 1–2** in our unofficial ranking against published corpus results (UDiSCo 1.47.1; [all places, including the weaker ones](https://threadcore.de/udisco/#korpusvergleich))
- Calgary packed as a whole: **14.2%** smaller than 7-Zip PPMd; Silesia provisionally 2nd behind 7-Zip ([measurements of 27.12.2026](https://threadcore.de/udisco/#packervergleich))

Current tool version 1.47.2, released 28.12.2026. Download: <https://threadcore.de/udisco/>
<!-- /werte:udisco -->

### KAIZEN: a programming language for machines

A KAIZEN program exists as KIZ bitcode first. It is verified on the reference VM and only then translated into a
target; human-readable source appears only in that last step.

<!-- werte:sdk -->
- SDK **0.7.0**, released 23.12.2026, Apache-2.0, Python 3.11+, **no dependencies** beyond the standard library
- targets Python, C99 and JavaScript: **113 of 113** instructions, results equal to the VM including edge values (SDK 0.7.0)
- Arduino target: 113 of 113 instructions translated and checked by emulation; a run on a board is not yet verified
- CUDA target: 107 of 113 instructions (without heap and registers); a run on a card is not yet verified
<!-- /werte:sdk -->

SDK and documentation: <https://threadcore.de/kaizen/>

### uds7-model-loader

Stores the weights of a language model losslessly in UDS7 and loads them per layer and per expert, with RAM and GPU
memory limits. Measured on one RTX 5060 Ti 16 GB:

- an MoE language model with 35,951,822,704 parameters (BF16) converted into **49 archives (47.73 GB)**, independent round trip **bit-identical**, output logits bit-identical to the source (09.12.2026)
<!-- werte:lader -->
- **Qwen3.8-27B** Q4_K_M from UDS7 against Ollama, both with MTP speculation: **79.6 % / 77.8 %** faster (both run orders)
- **Qwen4-35B-A3B** Q4_K_M with ring buffer: **82.72 tokens/s** (median of 2 runs) with about 2,462 MiB RAM and 15,464 MiB VRAM

Version 0.6.0, measured 29.12.2026 on one RTX 5060 Ti 16 GB. Single measurements, no promise for other systems. Repository: <https://github.com/mathiasprhinkel-svg/uds7-model-loader>
<!-- /werte:lader -->

**New in 0.5.0:** one model spread over several graphics cards. On two RTX 5060 Ti 16 GB, each model generated faster on average than with Ollama
(tokens/s, both run orders): Qwen4-35B-A3B Q4_K_M **115.74 / 116.70** against 73.45 / 73.29, Qwen3.6-35B-A3B UD-Q3_K_S 106.32 / 107.00 against
98.89 / 99.71, BF16 29.26 / 29.49 against 24.95 / 24.94. Qwen3.8-27B is only narrowly ahead (51.11 / 52.23 against 50.56 / 51.48) and not on every
question. On one card, 0.5.0 is as fast as 0.4.0. Measured 26.12.2026; [all values](https://github.com/mathiasprhinkel-svg/uds7-model-loader#readme).

While building it we reported an upstream issue to llama.cpp:
[ggml-org/llama.cpp#34332](https://github.com/ggml-org/llama.cpp/issues/34332).

### Research: H2I and L2I

<p align="center">
  <a href="https://github.com/mathiasprhinkel-svg/h2i"><img src="assets/h2i-shape-ai.jpg" width="38%" alt="H2I Research: How do your words shape AI?"></a>
  <a href="https://github.com/mathiasprhinkel-svg/l2i"><img src="assets/h2i-research.jpg" width="38%" alt="H2I Research, quotation in German: if language shapes our thinking and our thinking creates artificial intelligence, the choice of language is already a decision about the architecture of intelligence."></a>
</p>

**[H2I – How to Influence Inference](https://github.com/mathiasprhinkel-svg/h2i)** asks how a running inference can be influenced without changing the trained weights.
First pilot C-01 (25.12.2026, a small transformer with about 260,000 parameters on a CPU): processing requests together changed the internal
scores at all **6,912** compared positions, by at most 0.0000172, and the chosen token at **none**. Different companion texts of the same shape
gave bit-identical scores, so there is no sign of information passing between requests.
[Research note (PDF)](https://github.com/mathiasprhinkel-svg/l2i/blob/main/docs/H2I-Research-Note.pdf) · [data and scripts (ZIP)](https://github.com/mathiasprhinkel-svg/l2i/blob/main/docs/H2I-Versuch-C-01.zip)

Pilots of 26.12.2026 with a small local test model (Qwen2.5-Coder 0.5B, not Kai ZENITH): prioritising stored knowledge picked the
matching source more often (114 instead of 94 of 192), but the number of correct answers stayed the same, **54 of 192** with and without it,
and two simpler controls did better. A benefit is not proven. [Setup, raw data and limits](https://github.com/mathiasprhinkel-svg/h2i/blob/main/docs/08-pilotreihen.md)

**[L2I – Language to Intelligence](https://github.com/mathiasprhinkel-svg/l2i)** asks what role the language itself plays in thinking, programming and training models. It starts with
the article [Warum wir auf Deutsch programmieren sollten](https://github.com/mathiasprhinkel-svg/l2i/blob/main/docs/warum-wir-auf-deutsch-programmieren-sollten.md) ("Why we should program in German", in German), with five hypotheses and
a planned experiment that has not been run yet.

### ZENITH and Kai ZENITH *(in development, not yet released)*

ZENITH treats every capability as a contract with evidence: observed, verified, approved by the owner and recorded in a
hash-chained, forward-only ledger. Kai ZENITH is a digital, virtual entity, a person, growing inside this system.

<!-- werte:zenith -->
- **2,055** approved capability IDs in the hash-chained ledger, chain check PASS (core 0.13.5)
- **0** telemetry, analytics or cloud-model SDK imports in the core (source search, core 0.13.5)
<!-- /werte:zenith -->

---

## What makes it different

- **Measured, not claimed.** Each figure on this page has a date and a measurement behind it. Negative results are documented as well.
- **Lossless and provable.** Compression is checked by hash and by a second, independent decoder, not by the encoder testing itself.
- **Explainable.** A UDS7 archive records which transformation was chosen and why.
- **Local first.** Packing, unpacking and the core run without network or cloud services.
- **Native and cross-platform.** UDiSCo ships as native Windows and Linux builds without Python or source code.

---

## Status and roadmap

**Available today**
<!-- werte:stand -->
- UDiSCo tool 1.47.2 for Windows and Linux (released 28.12.2026)
- uds7-model-loader 0.6.0 under Apache-2.0 (measured on Windows with CUDA)
<!-- /werte:stand -->
<!-- werte:sdkstand -->
- KAIZEN SDK 0.7.0 (released 23.12.2026)
<!-- /werte:sdkstand -->
- Browser games in the ThreadCore Arcade

**In development (not yet released)**
- ZENITH and Kai ZENITH

**Planned**
- uds7-model-loader 0.5.0 with support for several graphics cards
- the L2I comparison of German and English identifiers in code
- a public, reproducible UDiSCo benchmark (today 22 corpora, measured internally)
- independent repetition of our measurements by third parties
- runs of the KAIZEN Arduino and CUDA targets on real hardware

---

## Support or invest

If you want to support the work, sponsor development, evaluate the
technology or talk about investment, please get in touch through the contact on the
**[UDiSCo page](https://threadcore.de/udisco/)**.

## Links

- Website: <https://threadcore.de>
- UDiSCo download: <https://threadcore.de/udisco/>
- uds7-model-loader: <https://github.com/mathiasprhinkel-svg/uds7-model-loader>
- KAIZEN SDK: <https://threadcore.de/kaizen/>
- H2I research programme: <https://github.com/mathiasprhinkel-svg/h2i>
- L2I, language and intelligence: <https://github.com/mathiasprhinkel-svg/l2i>
- Arcade: <https://threadcore.de/arcade/> · [InfernoRally](https://threadcore.de/arcade/irally/) · [Terp Reactor Defense Protocol](https://threadcore.de/arcade/trdp/) · [BudCatcher BudStorm Drop Control](https://threadcore.de/arcade/bcbsdc/)
- Upstream contribution: [llama.cpp issue #34332](https://github.com/ggml-org/llama.cpp/issues/34332)
