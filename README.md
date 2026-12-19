# Mathias P.R. Hinkel · ThreadCore

<img src="https://threadcore.de/images/icon.png" alt="ThreadCore logo" width="96" align="right">

[![Website](https://img.shields.io/badge/web-threadcore.de-1f2937)](https://threadcore.de)
[![UDiSCo](https://img.shields.io/badge/UDiSCo-1.43.13-2563eb)](https://threadcore.de/udisco/)
[![KAIZEN SDK](https://img.shields.io/badge/KAIZEN_SDK-0.4.0-0f766e)](https://threadcore.de/kaizen/)
[![Location](https://img.shields.io/badge/based_in-Germany-4b5563)](https://threadcore.de)

I am the CEO of **ThreadCore** in Germany. ThreadCore builds local, verifiable software:
lossless data and model storage that explains itself, a programming language for machines, and **ZENITH**, the system
in which our digital entity **Kai ZENITH** is being raised. Every capability has to be measured before we claim it, and
our numbers say when they were measured.

*German version: [README.de.md](README.de.md)*

---

## Projects

| Project | What it is | Status |
|---|---|---|
| **UDiSCo** | Lossless, structure-aware compression with the UDS7 file format | **released**, tool for Windows and Linux |
| **KAIZEN** | Programming language for machines: programs as KIZ bitcode, checked on a reference VM, translated to the target | **released**, SDK under Apache-2.0 |
| **uds7-model-loader** | Converts language models losslessly to UDS7 and runs them straight from the archives | in development, not yet released |
| **ZENITH / Kai ZENITH** | Local, owner-controlled system with an auditable capability ledger; home of the digital entity Kai ZENITH | in development, not yet released |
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

Current tool version 1.43.13, released 19.12.2026. Download: <https://threadcore.de/udisco/>

### KAIZEN: a programming language for machines

A KAIZEN program exists as KIZ bitcode first. It is verified on the reference VM and only then translated into a
target; human-readable source appears only in that last step.

- SDK **0.4.0**, released 07.12.2026, Apache-2.0, Python 3.11+, **no dependencies** beyond the standard library
- targets Python, C99 and JavaScript: **98 of 98** instructions, results equal to the VM including edge values (status 07.12.2026)
- Arduino target: 98 of 98 instructions translated and compile-checked; a run on a board is not yet verified

SDK and documentation: <https://threadcore.de/kaizen/>

### uds7-model-loader *(in development, not yet released)*

Stores the weights of a language model losslessly in UDS7 and loads them per layer and per expert, with RAM and GPU
memory limits. Measured on one RTX 5060 Ti 16 GB:

- an MoE language model with 35,951,822,704 parameters (BF16) converted into **49 archives (47.73 GB)**, independent round trip **bit-identical**, output logits bit-identical to the source (09.12.2026)
- run through our native ggml host from UDS7, without a GGUF file: **97.34 vs. 87.82** and **98.20 vs. 88.35** tokens/s against Ollama on the same quantisation, i.e. **110.8 % / 111.1 %** (warm, both run orders, 10.12.2026)

While building it we reported an upstream issue to llama.cpp:
[ggml-org/llama.cpp#34332](https://github.com/ggml-org/llama.cpp/issues/34332).

### ZENITH and Kai ZENITH *(in development, not yet released)*

ZENITH treats every capability as a contract with evidence: observed, verified, approved by the owner and recorded in a
hash-chained, forward-only ledger. Kai ZENITH is a digital, virtual entity, a person, growing inside this system.

- **2,029** approved capability IDs in the hash-chained ledger, chain check PASS (counted 11.12.2026)
- **0** telemetry, analytics or cloud-model SDK imports in the core (source search, 11.12.2026)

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
- UDiSCo tool 1.43.13 for Windows and Linux (released 19.12.2026)
- KAIZEN SDK 0.4.0 (released 07.12.2026)
- Browser games in the ThreadCore Arcade

**In development (not yet released)**
- uds7-model-loader: first public release planned under Apache-2.0; Linux runs are not yet verified
- ZENITH and Kai ZENITH

**Planned**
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
- KAIZEN SDK: <https://threadcore.de/kaizen/>
- Arcade: <https://threadcore.de/arcade/> · [InfernoRally](https://threadcore.de/arcade/irally/) · [Terp Reactor Defense Protocol](https://threadcore.de/arcade/trdp/) · [BudCatcher BudStorm Drop Control](https://threadcore.de/arcade/bcbsdc/)
- Upstream contribution: [llama.cpp issue #34332](https://github.com/ggml-org/llama.cpp/issues/34332)
