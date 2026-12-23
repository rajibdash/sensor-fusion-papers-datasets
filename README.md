# sensor-fusion-papers-datasets

# Sensor Fusion in Integrated Sensing and Communication (ISAC): Research Papers & Datasets

A curated reference guide covering open-source datasets, multimodal fusion architectures (RF + Vision/LiDAR), 
cooperative multi-node RF sensing, and foundational standardization documents for 6G ISAC environments.

---

## 1. Open-Source Datasets for ISAC & Sensor Fusion

| Dataset | Type | Modalities Included | Scale & Scenarios | Access / Repository |
| :--- | :--- | :--- | :--- | :--- |
| **DeepSense 6G** | Real-World Measurements | mmWave wireless (60 GHz), RGB Camera, 3D LiDAR, Radar, GPS/Position | 1M+ synchronized data samples across 40+ indoor/outdoor scenarios (V2I, V2V, UAVs, RIS, pedestrians, distributed sensing) | [DeepSense 6G Portal](https://deepsense6g.net/) / [IEEE DataPort](https://ieee-dataport.org/documents/deepsense-6g-large-scale-real-world-multi-modal-sensing-and-communication-dataset) |
| **SynthSoM** | Synthetic Simulation (AirSim + WaveFarer + Wireless InSite) | RF comms (140K channel matrices), mmWave radar (136K waveforms, 38K point clouds), 145K RGB images, 290K depth maps, 79K LiDAR point clouds | ~3 TB across urban, suburban, and rural air-ground multi-link cooperative scenarios (vehicles & UAVs) | [arXiv:2501.07459](https://arxiv.org/html/2501.07459v1) / [Nature Scientific Data](https://www.nature.com/articles/s41597-025-05065-x.pdf) |
| **NVIDIA Aerial ISAC SRS I/Q** | Real-World / Testbed Evaluation | Bistatic/multistatic 5G NR uplink SRS I/Q traces (`srs_iq.trace`), synchronized MP4 video, camera-derived ground truth | ~141 GB across 9 outdoor runs (438,593 SRS records, 1,885 ground-truth samples) | [Hugging Face Dataset](https://huggingface.co/datasets/nvidia/aerial-isac-srs-iq) / [NVIDIA Aerial ISAC SDK](https://github.com/NVIDIA/aerial-isac-sdk) |
| **Sensiverse** | Offline Ray-Tracing / Channel Dataset | Multi-frequency RF sensing channels (3.5 GHz, 10 GHz, 26 GHz, 100 GHz) | 15+ TB across 25+ cities and 100+ 3D OpenStreetMap scenes for target detection & environment reconstruction | [Sensiverse Project Page](https://sensiverse.github.io/) |
| **mmHSense** | Real-World Distributed Testbed | Multi-modal and distributed bi-static/multi-static mmWave ISAC data | Human sensing, activity tracking, and multi-static network topologies | [IEEE DataPort (mmHSense)](https://ieee-dataport.org/documents/mmhsense-multi-modal-and-distributed-mmwave-isac-datasets-human-sensing) |

---

## 2. Research Papers: Multimodal ISAC (RF + Vision / LiDAR)

These studies focus on fusing wireless communication signals with optical or depth sensors to overcome single-modal RF limitations such as low angular resolution, multipath clutter, and high beam-training overhead.

1. **A Unified Cloud-Edge-Terminal Framework for Multimodal Integrated Sensing and Communication**
   * **Authors:** Y. Peng, L. Xiang, K. Yang, F. Jiang, K. Wang, C. Masouros
   * **Venue / Year:** arXiv (`arXiv:2506.22507`), 2025/2026
   * **Key Focus:** Proposes a hierarchical Cloud-Edge-Terminal (CET) architecture combining radar, LiDAR, and cameras using large AI models, semantic communications, and multi-agent systems across Global Fusion (GFM), Cooperative Relay (CRM), and Peer Interaction (PIM) modes.
   * **Link:** [https://arxiv.org/abs/2506.22507](https://arxiv.org/abs/2506.22507)

2. **A Camera-Cooperative ISAC Framework for Multimodal Non-Cooperative UAVs Sensing**
   * **Authors:** W. Wu, L. Xiang, K. Yang
   * **Venue / Year:** IEEE Journal of Selected Topics in Signal Processing / arXiv (`arXiv:2605.22090`), 2026
   * **Key Focus:** Pairs cameras for wide-area airspace detection with ISAC waveforms for high-precision tracking. Introduces Vision-to-Echo Data Alignment (V2EDA) via cross-attention and reduces beam steering overhead by ~71% on DeepSense 6G.
   * **Link:** [https://arxiv.org/abs/2605.22090](https://arxiv.org/abs/2605.22090)

3. **Multimodal Mixture-of-Experts for ISAC in Low-Altitude Wireless Networks**
   * **Authors:** See arXiv record (`arXiv:2512.01750`)
   * **Venue / Year:** arXiv, 2025
   * **Key Focus:** Uses a sparse Mixture-of-Experts (MoE) neural architecture to dynamically weight visual, radar, LiDAR, and positional streams based on real-time wireless channel conditions and sensor reliability.
   * **Link:** [https://arxiv.org/abs/2512.01750](https://arxiv.org/abs/2512.01750)

4. **Multi-Sensor Fusion Based Environment Reconstruction in Integrated Sensing and Communications (ISAC) for 6G**
   * **Authors:** C. Zhao, B. Lin, F. Gao
   * **Venue / Year:** IEEE/CIC International Conference on Communications in China (ICCC), 2024
   * **Key Focus:** Merges 6G communication signaling with camera imagery to reconstruct 3D environments, demonstrating significant accuracy improvements over camera-only methods in adverse weather (rain and snow).
   * **Search Reference:** [IEEE Xplore Search](https://ieeexplore.ieee.org/search/searchresult.jsp?queryText=Multi-Sensor+Fusion+Based+Environment+Reconstruction+in+Integrated+Sensing+and+Communications)

5. **SIMAC: A Semantic-Driven Integrated Multimodal Sensing and Communication Framework**
   * **Authors:** Y. Peng, L. Xiang, K. Yang, D. O. Wu
   * **Venue / Year:** IEEE Journal on Selected Areas in Communications (JSAC), 2025
   * **Key Focus:** Leverages joint source-channel coding (JSCC) for simultaneous multimodal sensing, decoding, and low-latency transmission in bandwidth-constrained environments.
   * **Search Reference:** [IEEE Xplore Search](https://ieeexplore.ieee.org/search/searchresult.jsp?queryText=SIMAC+Semantic-Driven+Integrated+Multimodal+Sensing+and+Communication)

---

## 3. Research Papers: Multi-Node & Cooperative RF Fusion

Rather than adding external optical/depth hardware, these papers focus on fusing RF sensing measurements across distributed base stations, user devices, or multiple frequency bands.

1. **Cooperative Sensing for 6G ISAC: Concept, Key Technologies, Performance Evaluation, and Field Trial**
   * **Authors:** G. Liu et al.
   * **Venue / Year:** Engineering (Elsevier), 2026
   * **Key Focus:** Presents architectures and real-world cellular field trials for multi-node cooperative sensing, detailing how distributed base stations fuse echo data to eliminate blind spots.
   * **Search Reference:** [ScienceDirect Search](https://www.sciencedirect.com/search?qs=Cooperative%20Sensing%20for%206G%20ISAC%20Concept%20Key%20Technologies)

2. **Multi-Base Localization Fusion in ISAC Systems: Scheme Design and Performance Evaluation**
   * **Authors:** Z. Wang, X. Chen, W. Wang
   * **Venue / Year:** IEEE Transactions on Vehicular Technology, 2025/2026
   * **Key Focus:** Evaluates signal-level and symbol-level data fusion algorithms across multiple cellular base stations to improve target localization accuracy.
   * **Search Reference:** [IEEE Xplore Search](https://ieeexplore.ieee.org/search/searchresult.jsp?queryText=Multi-Base+Localization+Fusion+in+ISAC+Systems)

3. **Multi-Point Integrated Sensing and Communication: Fusion Model and Functionality Selection**
   * **Authors:** G. Li, S. Wang, K. Ye, M. Wen
   * **Venue / Year:** arXiv, 2022
   * **Key Focus:** Investigates how distributed ISAC transceivers fuse sensing measurements while dynamically selecting node roles (transmitter, sensing receiver, or communication relay).
   * **Search Reference:** [arXiv Search](https://arxiv.org/search/?query=Multi-Point+Integrated+Sensing+and+Communication+Fusion+Model+and+Functionality+Selection&searchtype=all)

---

## 4. Foundational Surveys & Standardization Reports

1. **Integrated Radio Sensing Capabilities for 6G Networks: AI/ML Perspective**
   * **Venue / Year:** IEEE Communications Surveys & Tutorials, 2026
   * **Key Focus:** Comprehensive survey detailing AI-driven fusion of physical object sensing (radar) and spectrum sensing for localization and 3D environment mapping.
   * **Link:** [Full-Text PDF (Chalmers Research)](https://research.chalmers.se/publication/551083/file/551083_Fulltext.pdf)

2. **ETSI GR ISC 001: Integrated Sensing And Communications (ISAC); Use Cases and Deployment Scenarios**
   * **Organization / Year:** European Telecommunications Standards Institute (ETSI), 2025
   * **Key Focus:** Industry standardization group report outlining 18 6G ISAC use cases and defining architectural frameworks for fusing 6G RF sensing data with non-6G external sensors.
   * **Link:** [ETSI Standards Portal](https://www.etsi.org/standards)
