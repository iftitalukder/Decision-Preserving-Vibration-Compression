# Decision-Preserving Vibration Compression

Reproducibility materials for **Decision-Preserving Compression of Industrial Vibration Sensor Data via Overlap-Aware Jacobian Correction**, by Khalid Hossen, Department of Mechatronics Engineering, Rajshahi University of Engineering & Technology (RUET), Bangladesh.

## Overview

The implementation evaluates decision-preserving compression for offline replay of machine-tool vibration monitoring. Corrected scalar coding preserves all 237,078 evaluated threshold comparisons across 252 physical recordings, with 80.59% storage savings relative to the nominal 16-bit reference. The protected decisions are those computed from the source indicator; they are not independently validated chatter labels.

## Reproducibility archive

The archive is named `IEEE_Sensors_Final_Reproducibility_License_Checked.zip` (17,159,829 bytes). Extract it before using the supplied scripts. Its SHA-256 digest is:

```text
3d6f41b1926a0aa734b536d67636e0f84d16f4c60d074fdde61e6aab1fb4750c
```

The archive contains the following directories:

| Directory | Contents |
| --- | --- |
| `source/analysis/` | Experimental tables and analysis scripts |
| `source/reproduction/` | Physical, simulated and stress-test implementations, manifests and results |
| `repair_audit/` | Fixed-body correction ablation |
| `followup/` | Matched precision-only baselines, independent verification, lossless and perturbation controls |

Read the archive's `README.txt` and experiment-specific instructions before running the code.

### Recompute the follow-up summary tables

From the extracted archive root, using Python with the dependencies specified in the supplied instructions:

```bash
cd followup
python summarize_followup.py
python summarize_q_grid.py
```

These summary scripts use the supplied per-record results and do not require downloading the external datasets. Full source experiments have additional dependencies, storage requirements and source-access prerequisites.

## Data access and rights

The physical input source is [Machining Chatter Detection Program](https://github.com/Yang51st/Machining-Chatter-Detection-Program/tree/f850dc5a1cae3fe69eaf6f3ee1dfce1cad2aa8ab). The simulated source is [Digital Machining Database v17](https://www.kaggle.com/datasets/tonylschmitz/digital-machining-database), also available through an [unmodified mirror](https://huggingface.co/datasets/gomezmfg/digital-machining-database) declaring CC BY-ND 4.0.

Raw third-party recordings, source-file previews and derived waveform bitstreams are not included. The archive contains research code, manifests, source hashes, parsing metadata and computed experimental metrics. Source access and use remain subject to the respective rights holders' terms. No license was located in the checked standard locations of the physical source repository. Obtain any required permission before reuse or redistribution. Exact stream replay requires authorized access to the corresponding encoded streams.

## Contact

Khalid Hossen — ORCID [0009-0009-9244-8294](https://orcid.org/0009-0009-9244-8294).
