<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/bme-vik-mit-ftsrg-white.png">
    <img src="docs/bme-vik-mit-ftsrg-en.png" width="780" alt="BME, Faculty of Electrical Engineering and Informatics, Department of Artificial Intelligence and Systems Engineering, and the ftsrg Critical Systems Research Group">
  </picture>
</p>

<h1 align="center">Trust No Pool</h1>

<p align="center">
  <strong>Formal Security Analysis of BPMN Collaborations</strong><br>
  Martin Farkas and Imre Kocsis · BPM 2026, Toronto
</p>

<p align="center">
  Given a BPMN collaboration and a platform model, we find out who can cheat whom, before anyone builds it.
</p>

<p align="center">
  <a href="https://www.yorku.ca/events/bpm2026/program/main-track/"><img alt="Paper in the BPM 2026 main track" src="https://img.shields.io/badge/paper-BPM%202026-8A2432"></a>
  <a href="https://doi.org/10.5281/zenodo.20273971"><img alt="Artifact DOI 10.5281/zenodo.20273971" src="https://img.shields.io/badge/DOI-10.5281%2Fzenodo.20273971-8A2432"></a>
  <a href="https://tamarin-prover.com/"><img alt="Tamarin prover 1.8 or later" src="https://img.shields.io/badge/Tamarin-1.8%2B-8A2432"></a>
</p>

<p align="center">
  <a href="docs/preview.gif"><img src="docs/preview.gif" width="640" alt="Sixty-second silent teaser. A buyer awards one exclusive order to two suppliers. Both awards are authentic, and whether the deception succeeds depends on the platform."></a>
</p>

<p align="center">
  <a href="docs/BPM2026_Farkas_Infographic.png"><img src="docs/BPM2026_Farkas_Infographic.png" width="400" alt="Infographic: the problem, how we analyze it, the credential-protocol finding, and the wallet outlook. Opens at full size."></a>
</p>

## Links

- [Paper](https://www.yorku.ca/events/bpm2026/program/main-track/). The BPM 2026 main-track listing, Track I (Foundations). Toronto, 28 September to 2 October 2026. The proceedings volume is not out yet.
- [Artifact](https://doi.org/10.5281/zenodo.20273971). The archived copy of this repository on Zenodo.
- [Protocol paper](https://doi.org/10.1007/978-3-032-02929-4_4). *A Self-orchestration Model for Business Collaborations with Verifiable Process History Credentials*, BPM Forum 2025. The credential profile here encodes that protocol.
- [Tutorial](https://github.com/BlackLight54/avn-tamarin-tutorial). *Soundness Is Not Security*, our AVM'26 tutorial, with a smaller three-pool model, a take-home exercise, and the slides.

## What is in the paper

- A method. Correctness checks assume every pool follows the model. We drop that assumption, treat the collaboration as a security protocol with one dishonest pool and a stated platform, and let the Tamarin prover return a proof or an attack trace.
- An example. A four-pool procurement collaboration (buyer, regulator, two suppliers) checked against six properties under four platform profiles: authenticated messages, smart-contract orchestration, verifiable credentials, and a full Dolev-Yao network.
- A finding. With verifiable credentials and a non-atomic registry, both suppliers can accept the same exclusive order. Making the check and the write one atomic step rules the double award out.

## Cite

```bibtex
@inproceedings{farkas2026trustnopool,
  author    = {Farkas, Martin and Kocsis, Imre},
  title     = {Trust No Pool: Formal Security Analysis of {BPMN} Collaborations},
  booktitle = {Business Process Management (BPM 2026)},
  series    = {Lecture Notes in Computer Science},
  publisher = {Springer},
  year      = {2026},
  note      = {To appear}
}
```

To cite the artifact itself, use the DOI above or GitHub's "Cite this repository" button, which reads [CITATION.cff](CITATION.cff).

## Reproduce the results

This repository holds the Tamarin theories and the script behind the verification table in the paper. All 20 adversarial configurations (four platform profiles times four adversarial pools, with the credential profile in atomic and non-atomic variants) run from one theory file. The honest baseline runs with no flags.

### Repository structure

```
.
├── lemmas.spthy              # Main theory file (single entry point)
├── common/
│   ├── modelSetup.spthy      # Collaboration topology and process instantiation
│   ├── poolPA.spthy          # Honest behavior: Procurement Authority
│   ├── poolRA.spthy          # Honest behavior: Regulatory Authority
│   ├── poolSA.spthy          # Honest behavior: Supplier A
│   └── poolSB.spthy          # Honest behavior: Supplier B
├── profiles/
│   ├── Pi0/                  # Secure channel baseline (all honest)
│   ├── PiLC/                 # Loose coupling profile
│   ├── PiSC/                 # Smart contract profile
│   ├── PiVC/                 # VC-based profile
│   └── PiDY/                 # Full Dolev-Yao profile
├── run_all.sh                # Automated verification script
└── results/                  # Verification logs, written by run_all.sh
```

Each profile directory contains `delivery.spthy` (message delivery rules) and, where applicable, `adversary.spthy` (adversary capabilities).

### Prerequisites

- Tamarin prover 1.8.0 or later, from [tamarin-prover.com](https://tamarin-prover.com/). Tamarin needs Maude 2.7.1 or later and Haskell Stack. The official installation instructions install both.
- Bash 4 or later, for the script. This is the default on Linux and macOS.
- Linux, macOS, or WSL (Windows Subsystem for Linux).

Nothing else. The script uses only standard Unix utilities (`xargs`, `grep`, `nproc`).

### Automated (recommended)

`run_all.sh` runs all 20 configurations in parallel, collects the results, and compares them with the outcomes reported in the paper.

```bash
chmod +x run_all.sh
./run_all.sh
```

By default the script uses every CPU core. To limit parallelism:

```bash
./run_all.sh -j 4
```

On completion the script prints two tables. The first gives the proved or falsified status of each security property (G1, G2, G3, G4, G6a, G7) under each configuration. The second compares those results with the expected results from the paper and flags any mismatch. Logs go to `results/`.

### Manual (individual configurations)

To verify a single configuration, call Tamarin directly with the preprocessor flags:

```bash
# Example: Loose coupling profile, adversarial Procurement Authority
tamarin-prover --prove -D=PROFILE_LC -D=ADV_PA lemmas.spthy

# Example: VC-based profile with atomic VDR, adversarial Supplier A
tamarin-prover --prove -D=PROFILE_VC -D=ADV_SA -D=ATOMIC_VDR lemmas.spthy

# Example: Honest baseline (no flags)
tamarin-prover --prove lemmas.spthy
```

Available preprocessor flags:

| Flag | Description |
|------|-------------|
| `PROFILE_LC` | Loose coupling (authenticated channels) |
| `PROFILE_SC` | Smart contract orchestration |
| `PROFILE_VC` | VC-based self-orchestration |
| `PROFILE_DY` | Full Dolev-Yao network adversary |
| *(none)* | Secure channel baseline (all honest) |
| `ADV_PA` | Procurement Authority is adversarial |
| `ADV_RA` | Regulatory Authority is adversarial |
| `ADV_SA` | Supplier A is adversarial |
| `ADV_SB` | Supplier B is adversarial |
| `ATOMIC_VDR` | Atomic VDR semantics (only with `PROFILE_VC`) |

### Estimated runtime

Runtime depends on hardware. On a 12-core x86 machine with 96 GB RAM the full suite finishes in under 2 minutes. Individual configurations usually finish within 30 seconds.
