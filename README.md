<h1 align="center">Sensor Fusion in Integrated Sensing and Communication (ISAC): Research Papers &amp; Datasets</h1>

<p align="center">
  <a href="https://github.com/rajibdash/sensor-fusion-papers-datasets/blob/main/LICENSE"><img src="https://img.shields.io/github/license/rajibdash/sensor-fusion-papers-datasets" alt="License"></a>
  <a href="https://github.com/rajibdash/sensor-fusion-papers-datasets/commits/main"><img src="https://img.shields.io/github/last-commit/rajibdash/sensor-fusion-papers-datasets" alt="Last commit"></a>
  <a href="https://github.com/rajibdash/sensor-fusion-papers-datasets/stargazers"><img src="https://img.shields.io/github/stars/rajibdash/sensor-fusion-papers-datasets" alt="GitHub stars"></a>
  <a href="#1-open-source-datasets-for-isac--sensor-fusion"><img src="https://img.shields.io/badge/Datasets-ISAC-blue" alt="Datasets"></a>
  <a href="#5-aiml-perspectives-for-isac--sensor-fusion"><img src="https://img.shields.io/badge/AI%2FML-Fusion-purple" alt="AI/ML"></a>
  <a href="#6-3gpp-isac-specifications-a-sensor-fusion-guide"><img src="https://img.shields.io/badge/3GPP-ISAC%20Specs-orange" alt="3GPP specifications"></a>
</p>

A curated reference guide covering open-source datasets, multimodal fusion architectures (RF + Vision/LiDAR), 
cooperative multi-node RF sensing, AI/ML methods for ISAC, 3GPP ISAC specifications, and foundational standardization documents for 6G ISAC environments.

## Table of Contents

- [1. Open-Source Datasets for ISAC & Sensor Fusion](#1-open-source-datasets-for-isac--sensor-fusion)
- [2. Research Papers: Multimodal ISAC (RF + Vision / LiDAR)](#2-research-papers-multimodal-isac-rf--vision--lidar)
- [3. Research Papers: Multi-Node & Cooperative RF Fusion](#3-research-papers-multi-node--cooperative-rf-fusion)
- [4. Foundational Surveys & Standardization Reports](#4-foundational-surveys--standardization-reports)
- [5. AI/ML Perspectives for ISAC & Sensor Fusion](#5-aiml-perspectives-for-isac--sensor-fusion)
  - [5.1 AI/ML Surveys & Overviews](#51-aiml-surveys--overviews)
  - [5.2 Foundation Models & Self-Supervised Learning](#52-foundation-models--self-supervised-learning)
  - [5.3 Learning-Based Cooperative Sensing & Fusion](#53-learning-based-cooperative-sensing--fusion)
  - [5.4 Edge Intelligence & Federated Learning](#54-edge-intelligence--federated-learning)
- [6. 3GPP ISAC Specifications: A Sensor Fusion Guide](#6-3gpp-isac-specifications-a-sensor-fusion-guide)
  - [6.1 Specification Map](#61-specification-map)
  - [6.2 What Can Be Fused](#62-what-can-be-fused)
  - [6.3 Where Fusion Happens](#63-where-fusion-happens)
  - [6.4 Fusion Methodology and Algorithms](#64-fusion-methodology-and-algorithms)
  - [6.5 Performance Targets for Evaluating Fusion](#65-performance-targets-for-evaluating-fusion)
  - [6.6 Simulating Fusion: The ISAC Channel Model](#66-simulating-fusion-the-isac-channel-model)
  - [6.7 Security and Trust](#67-security-and-trust)
  - [6.8 What Comes Next: 6G](#68-what-comes-next-6g)

---

## 1. Open-Source Datasets for ISAC & Sensor Fusion

| Dataset | Type | Modalities Included | Scale & Scenarios | Access / Repository |
| :--- | :--- | :--- | :--- | :--- |
| **DeepSense 6G** | Real-World Measurements | mmWave wireless (60 GHz), RGB Camera, 3D LiDAR, Radar, GPS/Position | 1M+ synchronized data samples across 40+ indoor/outdoor scenarios (V2I, V2V, UAVs, RIS, pedestrians, distributed sensing) | [DeepSense 6G Portal](https://deepsense6g.net/) / [IEEE DataPort](https://ieee-dataport.org/documents/deepsense-6g-large-scale-real-world-multi-modal-sensing-and-communication-dataset) |
| **SynthSoM** | Synthetic Simulation (AirSim + WaveFarer + Wireless InSite) | RF comms (140K channel matrices), mmWave radar (136K waveforms, 38K point clouds), 145K RGB images, 290K depth maps, 79K LiDAR point clouds | ~3 TB across urban, suburban, and rural air-ground multi-link cooperative scenarios (vehicles & UAVs) | [arXiv:2501.07459](https://arxiv.org/html/2501.07459v1) / [Nature Scientific Data](https://www.nature.com/articles/s41597-025-05065-x.pdf) |
| **NVIDIA Aerial ISAC SRS I/Q** | Real-World / Testbed Evaluation | Bistatic/multistatic 5G NR uplink SRS I/Q traces (`srs_iq.trace`), synchronized MP4 video, camera-derived ground truth | ~141 GB across 9 outdoor runs (438,593 SRS records, 1,885 ground-truth samples) | [Hugging Face Dataset](https://huggingface.co/datasets/nvidia/aerial-isac-srs-iq) / [NVIDIA Aerial ISAC SDK](https://github.com/NVIDIA/aerial-isac-sdk) |
| **Sensiverse** | Offline Ray-Tracing / Channel Dataset | Multi-frequency RF sensing channels (3.5 GHz, 10 GHz, 26 GHz, 100 GHz) | 15+ TB across 25+ cities and 100+ 3D OpenStreetMap scenes for target detection & environment reconstruction | [Sensiverse Project Page](https://sensiverse.github.io/) |
| **mmHSense** | Real-World Distributed Testbed | Multi-modal and distributed bi-static/multi-static mmWave ISAC data | Human sensing, activity tracking, and multi-static network topologies | [IEEE DataPort (mmHSense)](https://ieee-dataport.org/documents/mmhsense-multi-modal-and-distributed-mmwave-isac-datasets-human-sensing) |
| **DeepVerse 6G** | Synthetic Simulation / Digital Twin (built on DeepMIMO ray tracing) | Wireless channels, mmWave radar, RGB images, LiDAR point clouds, position/IMU | Parametric generator with configurable communication and sensing settings (e.g., antenna count, radar waveform); the IEEE DataPort release provides one ~21.8 GB scenario and MATLAB generator scripts | [DeepVerse 6G Portal](https://deepverse6g.net/) / [IEEE DataPort](https://ieee-dataport.org/documents/deepverse-6g) |
| **Multimodal-Wireless** | Synthetic Simulation (CARLA + Sionna) | CSI, LiDAR, RGB and depth cameras, IMU, radar (all synchronized at 100 Hz) | ~160,000 frames across 4 virtual towns, 16 communication scenarios, and 3 weather conditions | [Project Page](https://le-liang.github.io/mmw/) / [arXiv:2511.03220](https://arxiv.org/abs/2511.03220) |
| **Great-X / Great-MCD** | Synthetic Simulation (Unreal Engine) | CSI, RGB, depth, LiDAR, radar, event data | 3M+ synchronized samples across urban/rural, day/night, and multiple UAV types and trajectories | [GitHub](https://github.com/hkw-xg/Great-MCD) / [arXiv:2507.08716](https://arxiv.org/abs/2507.08716) |
| **SiGMA** | Data Generation Pipeline (OpenStreetMap-based 3D scenes) | RGB images, LiDAR point clouds, positioning, FMCW radar I/Q, ray-traced channels (optional RIS) | Georeferenced urban scenes generated for user-selected sites | [GitHub](https://github.com/Trans-cending/SiGMA) / [arXiv:2611.20665](https://arxiv.org/abs/2611.20665) |
| **MM-Fi** | Real-World Measurements (human sensing) | Five synchronized modalities, including LiDAR, mmWave radar, and WiFi signals | 320K+ frames, 40 subjects, 27 action categories (pose estimation, action recognition) | [Project Page](https://ntu-aiot-lab.github.io/mm-fi) / [GitHub](https://github.com/ybhbingo/MMFi_dataset) / [arXiv:2305.10345](https://arxiv.org/abs/2305.10345) |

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

6. **Multimodal Transformers for Wireless Communications: A Case Study in Beam Prediction**
   * **Authors:** Y. Tian, Q. Zhao, Z. Kherroubi, F. Boukhalfa, K. Wu, F. Bader
   * **Venue / Year:** arXiv (`arXiv:2309.11811`), 2023
   * **Key Focus:** Extracts camera, LiDAR, and radar features with CNNs and fuses them through transformer encoders at each convolutional layer for sensing-assisted beam prediction.
   * **Link:** [https://arxiv.org/abs/2309.11811](https://arxiv.org/abs/2309.11811)

7. **A BEV-Fusion Based Framework for Sequential Multi-Modal Beam Prediction in mmWave Systems**
   * **Authors:** J. Zeng, C. Pan, H. Weng, R. Liu, H. Ren, J. Wang
   * **Venue / Year:** arXiv (`arXiv:2604.05668`), 2026
   * **Key Focus:** Fuses camera, LiDAR, radar, and GPS in a shared bird's-eye-view space with a temporal transformer, reaching ~87% distance-based accuracy on DeepSense 6G scenarios 32-34.
   * **Link:** [https://arxiv.org/abs/2604.05668](https://arxiv.org/abs/2604.05668)

8. **AMBER: An Adaptive Multimodal Mask Transformer for Beam Prediction with Missing Modalities**
   * **Authors:** C. Wen, B. Shi, M. Li, M.-M. Zhao, M.-J. Zhao, J. Wang
   * **Venue / Year:** arXiv (`arXiv:2512.11331`), 2025
   * **Key Focus:** Handles arbitrary missing image, LiDAR, radar, or GPS inputs using learnable modality tokens and a missing-modality-aware mask.
   * **Link:** [https://arxiv.org/abs/2512.11331](https://arxiv.org/abs/2512.11331)

9. **Occlusion-Aware Multimodal Beam Prediction and Pose Estimation for mmWave V2I**
   * **Authors:** A. Orimogunje, H. Park, K.-J. Cha, I. Orikumhi, S. Kim, D. Vukobratovic
   * **Venue / Year:** IEEE VTC / arXiv (`arXiv:2603.25799`), 2026
   * **Key Focus:** Transformer fusion of RGB, LiDAR, radar, GNSS, and mmWave power history to jointly predict beam index, blockage probability, and 2D position.
   * **Link:** [https://arxiv.org/abs/2603.25799](https://arxiv.org/abs/2603.25799)

10. **System-Level Comparison of Multimodal and In-Band mmWave Sensing for Beam Prediction in 6G ISAC**
   * **Authors:** A. Orimogunje, H. Park, I. Orikumhi, S. Kim, D. Vukobratovic
   * **Venue / Year:** arXiv (`arXiv:2601.01033`), 2026
   * **Key Focus:** Benchmarks each sensor alone and fused on DeepSense 6G Scenario 33, including latency. In-band mmWave power alone is already a strong predictor (98% Top-5), a useful baseline for judging fusion gains.
   * **Link:** [https://arxiv.org/abs/2601.01033](https://arxiv.org/abs/2601.01033)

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

4. **Cooperative ISAC Networks: Opportunities and Challenges**
   * **Authors:** K. Meng, C. Masouros, A. P. Petropulu, L. Hanzo
   * **Venue / Year:** IEEE Wireless Communications (accepted) / arXiv (`arXiv:2405.06305`), 2024
   * **Key Focus:** Overview of multi-cell cooperation at the task, data, and signal levels, with new metrics and sensing-communication tradeoffs.
   * **Link:** [https://arxiv.org/abs/2405.06305](https://arxiv.org/abs/2405.06305)

5. **Network-Level ISAC Design: State-of-the-Art, Challenges, and Opportunities**
   * **Authors:** K. Han, K. Meng, X.-Y. Wang, C. Masouros
   * **Venue / Year:** arXiv (`arXiv:2505.01295`), 2025
   * **Key Focus:** Reviews distributed cooperation schemes, interference management, and the synchronization challenges of networked ISAC.
   * **Link:** [https://arxiv.org/abs/2505.01295](https://arxiv.org/abs/2505.01295)

6. **Data Fusion for BS-UE Cooperative MIMO-OFDM ISAC**
   * **Authors:** Y. Ding, H. Jiang, X. Xu, Y. Liang, Y. Zeng
   * **Venue / Year:** arXiv (`arXiv:2509.12646`), 2025
   * **Key Focus:** Fuses base station monostatic and BS-UE bistatic sensing results to improve multi-target position and velocity estimates.
   * **Link:** [https://arxiv.org/abs/2509.12646](https://arxiv.org/abs/2509.12646)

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

3. **Integrated Sensing and Communications Over the Years: An Evolution Perspective**
   * **Authors:** D. Zhang, Y. Cui, X. Cao, et al.
   * **Venue / Year:** arXiv (`arXiv:2504.06830`), 2025
   * **Key Focus:** Traces ISAC from single-cell to multi-cell and from single-modal to multi-modal sensing, and reviews 3GPP, IEEE, and ITU standardization.
   * **Link:** [https://arxiv.org/abs/2504.06830](https://arxiv.org/abs/2504.06830)

---

## 5. AI/ML Perspectives for ISAC & Sensor Fusion

### 5.1 AI/ML Surveys & Overviews

1. **Intelligent Multi-Modal Sensing-Communication Integration: Synesthesia of Machines**
   * **Authors:** X. Cheng, H. Zhang, J. Zhang, et al.
   * **Venue / Year:** IEEE Communications Surveys & Tutorials / arXiv (`arXiv:2306.14143`), 2023
   * **Key Focus:** Generalizes ISAC beyond RF-only sensing into a unified framework for intelligent multi-modal sensing-communication integration.
   * **Link:** [https://arxiv.org/abs/2306.14143](https://arxiv.org/abs/2306.14143)

2. **Deep Learning-based Techniques for Integrated Sensing and Communication Systems: State-of-the-Art, Challenges, and Opportunities**
   * **Authors:** M. Temiz, Y. Zhang, Y. Fu, C. Zhang, C. Meng, O. Kaplan, C. Masouros
   * **Venue / Year:** IEEE Open Journal of the Communications Society, vol. 6, 2025
   * **Key Focus:** Reviews deep learning methods for ISAC as lower-complexity alternatives to iterative and optimization-based designs.
   * **Link:** [https://arxiv.org/abs/2509.06968](https://arxiv.org/abs/2509.06968)

3. **Integrated Sensing and Communication for 6G: Ten Key Machine Learning Roles**
   * **Authors:** U. Demirhan, A. Alkhateeb
   * **Venue / Year:** IEEE Communications Magazine / arXiv (`arXiv:2208.02157`), 2022
   * **Key Focus:** Accessible starting point covering ML for joint sensing and communication, sensing-aided communication, and communication-aided sensing, with DeepSense 6G results.
   * **Link:** [https://arxiv.org/abs/2208.02157](https://arxiv.org/abs/2208.02157)

4. **AI-Aided and AI-Oriented Integrated Sensing, Communication, and Computation: A Survey**
   * **Authors:** Y. Etiabi, W. Ajib, E. M. Amhoud, H. Elbiaze
   * **Venue / Year:** arXiv (`arXiv:2611.01521`), 2026
   * **Key Focus:** Examines AI both as a tool for optimizing integrated sensing, communication, and computation (ISCC) and as a workload that shapes its design.
   * **Link:** [https://arxiv.org/abs/2611.01521](https://arxiv.org/abs/2611.01521)

### 5.2 Foundation Models & Self-Supervised Learning

1. **Wireless Multimodal Foundation Model (WMFM): Integrating Vision and Communication Modalities for 6G ISAC Systems**
   * **Authors:** M. Farzanullah, H. Zhang, A. B. Sediq, A. Afana, M. Erol-Kantarci
   * **Venue / Year:** arXiv (`arXiv:2512.23897`), 2025
   * **Key Focus:** Aligns camera and channel embeddings by contrastive pretraining, then fine-tunes lightweight heads for localization and LoS/nLoS classification.
   * **Link:** [https://arxiv.org/abs/2512.23897](https://arxiv.org/abs/2512.23897)

2. **A Multi-Modal Foundational Model for Wireless Communication and Sensing**
   * **Authors:** V. Yazdnian, Y. Ghasempour
   * **Venue / Year:** arXiv (`arXiv:2602.04016`), 2026
   * **Key Focus:** Physics-guided self-supervised pretraining for representations that transfer across channel estimation, localization, and multi-antenna optimization.
   * **Link:** [https://arxiv.org/abs/2602.04016](https://arxiv.org/abs/2602.04016)

3. **Multi-Modal Data-Enhanced Foundation Models for Prediction and Control in Wireless Networks: A Survey**
   * **Authors:** H. Zhang, M. Farzanullah, M. Ghassemi, A. B. Sediq, A. Afana, M. Erol-Kantarci
   * **Venue / Year:** arXiv (`arXiv:2601.03181`), 2026
   * **Key Focus:** Surveys multi-modal foundation models for wireless prediction and control tasks, including available datasets and training methodologies.
   * **Link:** [https://arxiv.org/abs/2601.03181](https://arxiv.org/abs/2601.03181)

### 5.3 Learning-Based Cooperative Sensing & Fusion

1. **Cooperative ISAC for Joint Localization and Velocity Estimation in Cell-Free MIMO Systems**
   * **Authors:** Z. Wang, V. W. S. Wong, R. Schober
   * **Venue / Year:** IEEE Journal on Selected Areas in Communications (JSAC), vol. 44, 2026
   * **Key Focus:** Uses a distributed vector-quantized variational autoencoder (D-VQVAE) to compress sensing signals at each access point before central fusion, cutting fronthaul overhead.
   * **Link:** [https://arxiv.org/abs/2602.20319](https://arxiv.org/abs/2602.20319)

2. **Graph Learning for Cooperative Cell-Free ISAC Systems: From Optimization to Estimation**
   * **Authors:** P. Jiang, M. Li, R. Liu, Q. Liu
   * **Venue / Year:** arXiv (`arXiv:2507.06612`), 2025
   * **Key Focus:** Models the cell-free network as a heterogeneous graph to jointly learn access point modes, user association, precoding, and multi-target estimation.
   * **Link:** [https://arxiv.org/abs/2507.06612](https://arxiv.org/abs/2507.06612)

3. **Deep Learning-Based Data Fusion of 6G Sensing and Inertial Information for Target Positioning: Experimental Validation**
   * **Authors:** K. Muthineni, A. Artemenko, A. Grudnitsky, J. Vidal, M. Najar
   * **Venue / Year:** arXiv (`arXiv:2503.24253`), 2025
   * **Key Focus:** Fuses ISAC sensing with the target's on-board inertial data to improve indoor positioning accuracy.
   * **Link:** [https://arxiv.org/abs/2503.24253](https://arxiv.org/abs/2503.24253)

### 5.4 Edge Intelligence & Federated Learning

1. **Joint Sensing, Communication, and Computation for Vertical Federated Edge Learning in Edge Perception Network**
   * **Authors:** X. Cao, D. Wen, S. Bi, Y. Cui, G. Zhu, H. Hu, Y. C. Eldar
   * **Venue / Year:** arXiv (`arXiv:2512.03374`), 2025
   * **Key Focus:** Fuses complementary multi-view features from distributed devices by aggregating their embeddings with over-the-air computation.
   * **Link:** [https://arxiv.org/abs/2512.03374](https://arxiv.org/abs/2512.03374)

2. **Over-the-Air Multi-View Pooling for Distributed Sensing**
   * **Authors:** Z. Liu, Q. Lan, A. E. Kalør, P. Popovski, K. Huang
   * **Venue / Year:** arXiv (`arXiv:2302.09771`), 2023
   * **Key Focus:** Proposes AirPooling, which performs average or max pooling of multi-view sensing features over the wireless channel to relieve the communication bottleneck.
   * **Link:** [https://arxiv.org/abs/2302.09771](https://arxiv.org/abs/2302.09771)

3. **Integrated Sensing, Communication, and Computation for Over-the-Air Federated Edge Learning**
   * **Authors:** D. Wen, S. Xie, X. Cao, Y. Cui, J. Xu, Y. Shi, S. Cui
   * **Venue / Year:** IEEE Transactions on Wireless Communications (accepted) / arXiv (`arXiv:2508.15185`), 2025
   * **Key Focus:** Analyzes how sensing noise and aggregation distortion affect convergence, and jointly allocates resources under latency and energy budgets.
   * **Link:** [https://arxiv.org/abs/2508.15185](https://arxiv.org/abs/2508.15185)

---

## 6. 3GPP ISAC Specifications: A Sensor Fusion Guide

This section explains what 3GPP documents say about combining sensing data. Versions were checked against the 3GPP archive in December 2026; follow the links for the latest.

**The key point:** 3GPP defines the *inputs, architecture, measurements, and performance metrics* for fusion. It does **not** standardize a fusion algorithm; that choice is left to implementers.

**How to read the numbers:** a **TS** (Technical Specification) contains normative requirements, while a **TR** (Technical Report) records a study. Version 19.x.y belongs to Release 19, 20.x.y to Release 20, and so on. Versions below 3.0.0 are drafts.

### 6.1 Specification Map

| Document | Title / Topic | Group | Version Checked | Relevance to Fusion |
| :--- | :--- | :--- | :--- | :--- |
| [TR 22.837](https://www.3gpp.org/dynareport/22837.htm) | Study on ISAC (use cases) | SA1 | 19.4.0 | 5G use cases such as intruder detection, UAV tracking, automotive, factories, and health monitoring |
| [TS 22.137](https://www.3gpp.org/dynareport/22137.htm) | ISAC service requirements (Stage 1) | SA1 | 21.0.0 | Defines 3GPP and non-3GPP sensing data, and their joint processing |
| [TR 38.901](https://www.3gpp.org/dynareport/38901.htm) (clause 7.9) | Channel model for ISAC | RAN1 | 19.6.0 | Common simulation basis for testing sensing and fusion algorithms |
| [TR 23.700-14](https://www.3gpp.org/dynareport/23700-14.htm) | Study on ISAC architecture (Stage 2) | SA2 | 20.0.0 | Compares architectures, including distributed processing chains |
| [TS 23.137](https://www.3gpp.org/dynareport/23137.htm) | ISAC architecture and procedures (Stage 2) | SA2 | 20.1.0 | Defines the Sensing Function (SenF), which aggregates and processes data from multiple gNBs |
| [TR 38.765](https://www.3gpp.org/dynareport/38765.htm) | Study on ISAC for NR | RAN1 | 20.0.0 | Measurement levels, where fusion happens, and multi-node results |
| [TS 38.480](https://www.3gpp.org/dynareport/38480.htm) / [38.482](https://www.3gpp.org/dynareport/38482.htm) / [38.483](https://www.3gpp.org/dynareport/38483.htm) | Ns interface: principles, transport, and application protocol (NsAP) | RAN3 | 0.2.0 (drafts) | Carries sensing control and data between gNB and SenF |
| [TR 33.777](https://www.3gpp.org/dynareport/33777.htm) | Study on ISAC security and privacy | SA3 | 20.0.0 | Spoofing risks and plausibility checks across sensing observations |
| [TR 22.870](https://www.3gpp.org/dynareport/22870.htm) | Study on 6G use cases and service requirements | SA1 | 20.0.0 | Includes a dedicated multi-sensor fusion use case (clause 7.16) |
| [TR 38.914](https://www.3gpp.org/dynareport/38914.htm) | Study on 6G scenarios and requirements | RAN | 20.1.0 | Minimum 6G sensing performance targets |
| [TR 38.760-1](https://www.3gpp.org/dynareport/38760-1.htm) | Study on 6G Radio, RAN1 aspects | RAN1 | 1.0.0 (draft) | How to score fused detections from multiple nodes |
| [TR 23.801-01](https://www.3gpp.org/dynareport/23801-01.htm) | Study on 6G system architecture | SA2 | 0.11.0 (draft) | Options for bringing camera, LiDAR, and Wi-Fi data into 6G sensing |

### 6.2 What Can Be Fused

TS 22.137 defines these inputs:

| Input | Meaning | Examples |
| :--- | :--- | :--- |
| **3GPP sensing data** | Derived from 3GPP radio signals affected by an object or environment | Reflections measured by a gNB or UE |
| **Non-3GPP sensing data** | Provided by other sensors | Video, LiDAR, sonar, radar, Wi-Fi sensing |
| **Sensing assistance information** | Trusted third-party information that helps derive a result | Maps, UE position and velocity |

Two requirements matter most for sensor fusion, both subject to user consent, regulation, and operator policy (clause 5.2.1):

- The 5G system **shall** be able to collect non-3GPP sensing data from authorized sensors.
- The 5G system **should** support joint processing of 3GPP and non-3GPP sensing data to derive a *combined sensing result*.

Clause 7 applies the 5G requirements to 6G as well.

**What the Release 20 architecture covers:** TS 23.137 is narrower than these requirements. It covers only 3GPP radio sensing by gNBs, for detecting and tracking aerial objects such as drones. Camera or LiDAR fusion is therefore a service requirement, but not part of this architecture.

### 6.3 Where Fusion Happens

```mermaid
flowchart LR
    G1["gNB 1<br/>(Sensing Entity)"] -->|"sensing data (Ns)"| S["Sensing Function (SenF)<br/>aggregate, process, generate result"]
    G2["gNB 2<br/>(Sensing Entity)"] -->|"sensing data (Ns)"| S
    S -->|sensing result| N["NEF"]
    N --> A["External application (AF)"]
    S -->|sensing result| T["Trusted application (AF)"]
```

The SenF may be split into control (SenF-C) and processing (SenF-P) parts, with no standardized interface between them in Release 20.

TR 38.765 defines four measurement levels. The level decides how much processing the gNB does and what is left for the SenF to fuse:

| Level | What the gNB Reports | Fusion Type* | Work Left for the SenF | Reporting Load | Study Outcome |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **A** | Raw channel samples (amplitude and phase) | Signal-level | Almost all processing | Highest | Not supported |
| **B** | Delay, Doppler, and/or angle profiles | Signal/feature-level | Point/path extraction, clustering, cross-gNB fusion, detection, tracking | Tens of Mb to hundreds of Gb per TRP | Evaluated |
| **C** | Detected paths or points: range, velocity, angle or position, power, confidence | Point/feature-level | Clustering, cross-gNB fusion, detection, tracking | Several Kb to tens of Kb per TRP | **Agreed for specification** in a potential normative phase |
| **D** | Detected objects: position, 3D velocity, confidence | Object/decision-level | Object-level aggregation, inter-gNB detection and tracking | A few Kb per gNB | Depends on resolving possible privacy and security issues |

<sub>*The fusion type names are this guide's mapping to common sensor fusion terms, not 3GPP wording. Reporting load is per measurement payload. TRP = transmission/reception point.</sub>

### 6.4 Fusion Methodology and Algorithms

**What 3GPP says about algorithms**

- **TR 38.765 (5G):** its evaluation procedure lists fusion across multiple sensing transmitters/receivers, and tracking, as *optional* processing steps. It names 2D FFT and MUSIC only as examples of processing methods that companies may report.
- **TR 38.760-1 (6G):** companies report their own detection, tracking, and fusion algorithms. When fusion is used, the *fused* objects are the ones scored against the true targets.
- **TR 23.700-14 (Solution #23):** proposed chaining several processing functions, using fusion, AI/ML, or rule-based methods. This was a study proposal and did not become a standardized processing chain.
- **TR 23.801-01 (6G):** a draft solution places the fusion of 3GPP and non-3GPP data outside SA2's scope.

**Typical processing chain**

The steps follow TR 38.765. Apart from 2D FFT and MUSIC, the algorithms are **common choices from the radar and sensor fusion field, not 3GPP requirements**.

| Step | Purpose | Common Algorithms |
| :--- | :--- | :--- |
| 1. Parameter estimation | Get range, velocity, and angle from echoes | 2D FFT, MUSIC, ESPRIT |
| 2. Detection | Separate targets from noise and clutter | CFAR, learned detectors |
| 3. Clustering | Group points belonging to one object | DBSCAN |
| 4. Alignment | Put all nodes in one time and coordinate frame | Local-to-global coordinate transform, time synchronization |
| 5. Association | Match detections across nodes and over time | Nearest neighbor, Hungarian algorithm, JPDA |
| 6. Fusion | Combine matched measurements | Weighted least squares, Bayesian fusion, covariance intersection |
| 7. Tracking | Estimate motion over time | Kalman filter, EKF/UKF, particle filter, IMM |
| 8. Multimodal fusion | Add camera, LiDAR, or radar data | Transformers, bird's-eye-view fusion, mixture-of-experts (see Sections 2 and 5) |

Several TR 38.765 details feed directly into these steps: each Level C or D measurement includes a **confidence metric** that can weight the fusion, and **TRP location** and **coordinate transformation information** support alignment.

**Does multi-node fusion help?** In TR 38.765's UAV study, far more sources met all performance objectives when using measurements from several TRPs:

| Configuration | Single TRP | Multiple or All TRPs |
| :--- | :--- | :--- |
| Baseline 1 (52 dBm transmit power, 80 dB isolation) | 3 of 11 sources | **9 of 10 sources** |
| Baseline 2 (37 dBm transmit power, 65 dB isolation) | 2 of 9 sources | **7 of 9 sources** |

### 6.5 Performance Targets for Evaluating Fusion

**Study objectives and 6G targets**

| Metric | 5G NR UAV Study (TR 38.765) | 6G Indoor Factory (TR 38.914) | 6G Urban Macro (TR 38.914) |
| :--- | :--- | :--- | :--- |
| Detection | 5% missed detection | 95% detection | 95% detection |
| False alarm | 5% (Type 1 and Type 2) | 5% | 5% |
| Horizontal accuracy | 10 m | 2 m | 5 m |
| Vertical accuracy | 10 m | N/A | 8 m (depends on target type) |
| Velocity accuracy | 5 m/s | 2 m/s | 4 m/s |

Accuracy values are at 90% confidence. *Type 1* false alarms occur when no target is present; *Type 2* are detections that match no true target when targets are present.

**5G service categories (TS 22.137, Table 6.2-1, simplified)**

| Category | Typical Use | Horizontal / Vertical Accuracy | Max Latency | Refresh Interval | Missed Detection / False Alarm |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Object detection and tracking (coarse) | 10 m / 10 m | 1 s | 1 s | 5% / 2% |
| 2 | Object detection and tracking (outdoor) | 2 m / 5 m | 1 s | 0.2 s | 0.1-5% / 5% |
| 3 | Object detection and tracking (finer) | 1 m / 1 m | 0.1-5 s | 0.05-1 s | 2% / 2% |
| 4 | Object detection and tracking (finest) | 0.5 m / 0.5 m | 0.1-5 s | 0.1 s | 1% / 3% |
| 5 | Environment monitoring (rainfall, flooding) | 10 m / 0.2 m | 60 s | 60-600 s | 0.1-5% / 3% |
| 6 | Human motion monitoring | N/A | 60 s | 60 s | 5% / 5% |
| 7 | Hand gesture recognition | 0.2 m / 0.2 m | 5-50 ms | 0.1 s | 5% / 5% |

The confidence level is 95%, except 99% for public safety in Category 4. See the specification for velocity, resolution, and notes.

### 6.6 Simulating Fusion: The ISAC Channel Model

TR 38.901 clause 7.9 models the channel between a sensing transmitter and receiver as **target channels** plus a **background channel**. For fusion research, it provides:

- **Targets:** UAVs, vehicles, humans, automated guided vehicles (AGVs), and hazards on roads and railways.
- **Sensing modes:** monostatic (same location) or bistatic (separate locations), using TRPs and/or UEs.
- **Realism:** radar cross-section, polarization, spatial consistency, blockage, and moving scatterers.

It models radio only, so multimodal studies must pair it with camera or LiDAR data (see Section 1).

### 6.7 Security and Trust

Fused results are only as reliable as their inputs. TR 33.777 warns that attackers may inject, replay, or modify radio signals to create false detections. It suggests that implementations may check results for consistency over time, realistic motion, and **correlation across sensing observations**, which multi-node fusion can support. No specific countermeasure is standardized.

### 6.8 What Comes Next: 6G

- **Multi-sensor fusion use case:** TR 22.870 clause 7.16 describes cameras, radar, and sensing base stations jointly guiding UAV takeoff and landing, with the 6G network computing the fused result.
- **UEs as sensors:** TR 23.801-01 studies sensing by both RAN nodes and UEs.
- **Two paths for non-3GPP data (draft):** combine it in the application layer, or collect it through the 6G Sensing Function. The study had reached no conclusion in the version checked.

**Suggested reading order:** TS 22.137 (what is required) → TS 23.137 (architecture) → TR 38.765 (measurements and fusion split) → TR 38.901 clause 7.9 (simulation) → TR 22.870 clause 7.16 (6G multi-sensor fusion).
