<h1 align="center">Sensor Fusion in Integrated Sensing and Communication (ISAC): Research Papers &amp; Datasets</h1>

<p align="center"><strong>Author:</strong> Rajib Dash</p>

<p align="center">
  <a href="https://github.com/rajibdash/sensor-fusion-papers-datasets/blob/main/LICENSE"><img src="https://img.shields.io/github/license/rajibdash/sensor-fusion-papers-datasets" alt="License"></a>
  <a href="https://github.com/rajibdash/sensor-fusion-papers-datasets/commits/main"><img src="https://img.shields.io/github/last-commit/rajibdash/sensor-fusion-papers-datasets" alt="Last commit"></a>
  <a href="https://github.com/rajibdash/sensor-fusion-papers-datasets/stargazers"><img src="https://img.shields.io/github/stars/rajibdash/sensor-fusion-papers-datasets" alt="GitHub stars"></a>
  <a href="#1-open-source-datasets-for-isac--sensor-fusion"><img src="https://img.shields.io/badge/Datasets-ISAC-blue" alt="Datasets"></a>
  <a href="#5-aiml-perspectives-for-isac--sensor-fusion"><img src="https://img.shields.io/badge/AI%2FML-Fusion-purple" alt="AI/ML"></a>
  <a href="#6-3gpp-isac-specifications-a-sensor-fusion-guide"><img src="https://img.shields.io/badge/3GPP-ISAC%20Specs-orange" alt="3GPP specifications"></a>
</p>

A curated reference guide covering open-source datasets, multimodal fusion architectures (RF + Vision/LiDAR), 
cooperative multi-node RF sensing, AI/ML methods for ISAC, 3GPP ISAC specifications, Physical/L1 algorithms and KPIs, 
OTA testing, practical fusion design, sensing-communication trade-offs, fusion server design and testing, capacity trade-off,
vendor activities, and foundational standardization documents for 6G ISAC environments.

## Start Here

**The idea in one minute:** ISAC lets a mobile network *sense* objects, such as drones, with the same radio signals it 
uses for communication. **Sensor fusion** combines several base stations (gNBs), and optionally cameras or LiDAR, into 
one more reliable result.

Today, ISAC is not limiting to only Drone detection as target, now its beyond that for other targets.

**Choose your goal:**

| I Want To... | Read |
| :--- | :--- |
| Find datasets or papers | [Sections 1-5](#1-open-source-datasets-for-isac--sensor-fusion) |
| Understand what 3GPP defines | [Section 6](#6-3gpp-isac-specifications-a-sensor-fusion-guide) |
| **Build a simulation** | [7.1](#71-which-algorithms-to-simulate-first) → [7.6](#76-suggested-simulation-plan) → [Section 9](#9-practical-sensor-fusion-design) |
| Test real equipment | [Section 8](#8-ota-testing-guide-for-isac), starting with [8.1](#81-the-basic-idea) and [8.2](#82-four-test-stages) |
| Know what sensing costs the network | [Section 10](#10-sensing-and-communication-together) |
| Design or test a fusion server | [Section 11](#11-the-sensor-fusion-server) |
| Check security | [8.12](#812-sensor-fusion-security-tests) |
| See what vendors are doing | [Section 12](#12-vendor-activities-in-sensing-and-fusion) |
| Read only the main lessons | [Section 13](#13-conclusion) |

**New to the topic?** Read [6.2](#62-what-can-be-fused), [6.3](#63-where-fusion-happens), and [7.1](#71-which-algorithms-to-simulate-first) first.

**How far to trust the content:** linked papers and 3GPP documents are the sources. Text marked as an *example*, *engineering guidance*, or *calculated for this guide* is a starting point, not a standard. Several 3GPP documents are still drafts, so check the latest version before you rely on them. See also the [Disclaimer](#disclaimer).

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
- [7. Algorithms and KPIs for L1/PHY Simulation](#7-algorithms-and-kpis-for-l1phy-simulation)
  - [7.1 Which Algorithms to Simulate First](#71-which-algorithms-to-simulate-first)
  - [7.2 L1 Sensing Algorithms](#72-l1-sensing-algorithms)
  - [7.3 Multi-Node and Sensor Fusion Algorithms](#73-multi-node-and-sensor-fusion-algorithms)
  - [7.4 Sensing-Assisted Beam Management](#74-sensing-assisted-beam-management)
  - [7.5 KPIs for Performance and Efficiency](#75-kpis-for-performance-and-efficiency)
  - [7.6 Suggested Simulation Plan](#76-suggested-simulation-plan)
  - [7.7 cmWave (7-15 GHz) Considerations](#77-cmwave-7-15-ghz-considerations)
  - [7.8 Algorithms Covered in Each Paper](#78-algorithms-covered-in-each-paper)
- [8. OTA Testing Guide for ISAC](#8-ota-testing-guide-for-isac)
  - [8.1 The Basic Idea](#81-the-basic-idea)
  - [8.2 Four Test Stages](#82-four-test-stages)
  - [8.3 Choosing a Chamber Method](#83-choosing-a-chamber-method)
  - [8.4 Basic Radio Checks Before Sensing](#84-basic-radio-checks-before-sensing)
  - [8.5 Step-by-Step Chamber Test](#85-step-by-step-chamber-test)
  - [8.6 What to Measure](#86-what-to-measure)
  - [8.7 Bistatic Sensing Tests](#87-bistatic-sensing-tests)
  - [8.8 UE-Based Sensing Tests](#88-ue-based-sensing-tests)
  - [8.9 Sensor Fusion OTA Tests](#89-sensor-fusion-ota-tests)
  - [8.10 Waveform and TDD/FDD Pattern Tests](#810-waveform-and-tddfdd-pattern-tests)
  - [8.11 AI Target Identification Tests](#811-ai-target-identification-tests)
  - [8.12 Sensor Fusion Security Tests](#812-sensor-fusion-security-tests)
  - [8.13 Outdoor and Field Tests](#813-outdoor-and-field-tests)
  - [8.14 Common Mistakes](#814-common-mistakes)
  - [8.15 Quick Checklist](#815-quick-checklist)
- [9. Practical Sensor Fusion Design](#9-practical-sensor-fusion-design)
  - [9.1 Aligning the Sensors](#91-aligning-the-sensors)
  - [9.2 Matching and Tracking Targets](#92-matching-and-tracking-targets)
  - [9.3 Late Reports and Shared Errors](#93-late-reports-and-shared-errors)
  - [9.4 Placing the Nodes](#94-placing-the-nodes)
  - [9.5 Design Checklist](#95-design-checklist)
- [10. Sensing and Communication Together](#10-sensing-and-communication-together)
  - [10.1 Protecting Control Channels](#101-protecting-control-channels)
  - [10.2 Sharing the Data Channel](#102-sharing-the-data-channel)
  - [10.3 Channel Quality and Interference](#103-channel-quality-and-interference)
  - [10.4 Capacity Cost](#104-capacity-cost)
  - [10.5 Saving Energy](#105-saving-energy)
  - [10.6 Handling Unidentified Targets](#106-handling-unidentified-targets)
  - [10.7 How Sensor Fusion Helps, and What It Costs](#107-how-sensor-fusion-helps-and-what-it-costs)
  - [10.8 KPIs and Checklist](#108-kpis-and-checklist)
- [11. The Sensor Fusion Server](#11-the-sensor-fusion-server)
  - [11.1 Where It Sits](#111-where-it-sits)
  - [11.2 How It Interacts With Other Parts](#112-how-it-interacts-with-other-parts)
  - [11.3 Inside the Server](#113-inside-the-server)
  - [11.4 Sizing the Server](#114-sizing-the-server)
  - [11.5 Testing the Server](#115-testing-the-server)
  - [11.6 Related Work](#116-related-work)
  - [11.7 Checklist](#117-checklist)
- [12. Vendor Activities in Sensing and Fusion](#12-vendor-activities-in-sensing-and-fusion)
  - [12.1 Where Vendors Fit in the Sensing Chain](#121-where-vendors-fit-in-the-sensing-chain)
  - [12.2 Network and Chip Vendors](#122-network-and-chip-vendors)
  - [12.3 Test Equipment Vendors](#123-test-equipment-vendors)
  - [12.4 What Has Been Shown Publicly](#124-what-has-been-shown-publicly)
  - [12.5 Possible Future Improvements](#125-possible-future-improvements)
- [13. Conclusion](#13-conclusion)
- [Disclaimer](#disclaimer)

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

The SenF may be split into control (SenF-C) and processing (SenF-P) parts, with no standardized interface between them in Release 20. For its location, message flow, sizing, and testing, see [Section 11](#11-the-sensor-fusion-server).

TR 38.765 defines four measurement levels. The level decides how much processing the gNB does and what is left for the SenF to fuse:

| Level | What the gNB Reports | Fusion Type* | Work Left for the SenF | Reporting Load | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **A** | Raw channel samples (amplitude and phase) | Signal-level | Almost all processing | Highest | Not supported |
| **B** | Delay, Doppler, and/or angle profiles | Signal/feature-level | Point/path extraction, clustering, cross-gNB fusion, detection, tracking | Tens of Mb to hundreds of Gb per TRP | Evaluated |
| **C** | Detected paths or points: range, velocity, angle or position, power, confidence | Point/feature-level | Clustering, cross-gNB fusion, detection, tracking | Several Kb to tens of Kb per TRP | **Being specified**: per-point reports (options C4 or C5) |
| **D** | Detected objects: position, 3D velocity, confidence | Object/decision-level | Object-level aggregation, inter-gNB detection and tracking | A few Kb per gNB | **Being specified**: options D1-D4 in one common structure |

<sub>*The fusion type names are this guide's mapping to common sensor fusion terms, not 3GPP wording. Reporting load is per measurement payload. TRP = transmission/reception point.</sub>

**Status update (December 2026):** the TR 38.765 study agreed Level C and left Level D open, pending privacy and security review. Since then, a [draft NR ISAC status report](https://www.3gpp.org/FTP/tsg_ran/WG3_Iu/TSGR3_134/Inbox/Drafts/SR%20for%20ISAC/draft%20RP-26XXXX_SR%20for%20NR_ISAC%20CTC%20v1_QC_Eri.docx) records RAN3 agreements to support both Level C and Level D in Release 20. The protocol specification (TS 38.483) is still a draft, so details may change.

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

Fused results are only as reliable as their inputs. TR 33.777 warns that attackers may inject, replay, or modify radio signals to create false detections. It suggests that implementations may check results for consistency over time, realistic motion, and **correlation across sensing observations**, which multi-node fusion can support. No specific countermeasure is standardized. For how to test this, see [Section 8.12](#812-sensor-fusion-security-tests).

### 6.8 What Comes Next: 6G

- **Multi-sensor fusion use case:** TR 22.870 clause 7.16 describes cameras, radar, and sensing base stations jointly guiding UAV takeoff and landing, with the 6G network computing the fused result.
- **UEs as sensors:** TR 23.801-01 studies sensing by both RAN nodes and UEs.
- **Two paths for non-3GPP data (draft):** combine it in the application layer, or collect it through the 6G Sensing Function. The study had reached no conclusion in the version checked.

**Suggested reading order:** TS 22.137 (what is required) → TS 23.137 (architecture) → TR 38.765 (measurements and fusion split) → TR 38.901 clause 7.9 (simulation) → TR 22.870 clause 7.16 (6G multi-sensor fusion).

---

## 7. Algorithms and KPIs for L1/PHY Simulation

This section compares the algorithms used in the papers above and suggests which to simulate first, from the viewpoint of a RAN vendor's physical layer (L1), such as Ericsson's.

**How to read this section**

- **Reported results** come from the cited papers. They use different scenarios, bandwidths, and hardware, so **do not compare numbers across papers**.
- **L1 fit** and **priority** are this guide's engineering judgment, based on complexity, latency, fronthaul load, and training needs.
- This is **not an Ericsson position or product description**. The only Ericsson-specific evidence used is two public papers with Ericsson Research co-authors, marked **[E]**.
- Symbols: `N` = subcarriers, `M` = OFDM symbols, `A` = receive antennas, `P` = number of targets.

### 7.1 Which Algorithms to Simulate First

**The goal:** a base station sends a radio signal, receives the echoes, and works out *where* an object (such as a drone) is and *how fast* it moves. Several base stations then combine their answers to get a better one.

No single algorithm does all of this. It takes a chain of six steps, where each step uses the output of the one before:

```mermaid
flowchart LR
    E["Received echoes"] --> A["Step 1<br/>Clutter suppression"]
    A --> B["Step 2<br/>2D FFT"]
    B --> C["Step 3<br/>CFAR detection"]
    C --> G["Step 4<br/>Angle estimation"]
    G --> D["Step 5<br/>WLS fusion"]
    O["Detections from<br/>other base stations"] --> D
    D --> F["Step 6<br/>EKF tracking"]
    F --> H["Position, speed, path"]
```

#### Stage 1: Build this basic chain first

| Step | Question It Answers | What It Does | How to Tell It Works |
| :--- | :--- | :--- | :--- |
| **1. Clutter suppression** | Which echoes can I ignore? | Removes echoes from buildings, ground, and other static objects | The target stands out more clearly (higher SCNR) |
| **2. 2D FFT** | How far away, and how fast? | Turns the echoes into a map of distance versus speed | Small distance and speed errors |
| **3. CFAR detection** | Is this peak a real object or just noise? | Compares each point on the map with its surroundings and keeps the strong ones | Finds most targets (Pd) with few false alarms (Pfa) |
| **4. Angle estimation** | In which direction? | Compares the signal across antennas, using an FFT on the detected points only | Small angle error |
| **5. WLS fusion** | What do all base stations say together? | Combines their detections and trusts the more accurate ones more | Smaller error than the best single base station |
| **6. EKF tracking** | Where is it going? | Links detections over time into a smooth path and predicts the next position | Smooth path, few lost targets |

**Why start here?** These methods need no training data, are light enough to be realistic for L1, and are easy to debug. They also give you a **baseline**: a more advanced method is only worth using if it beats this chain.

#### Why not simply use a 3D FFT?

Distance alone only places the object somewhere on a sphere around the base station. The angle turns that into a position. Each extra FFT dimension adds one piece of information:

| Method | Distance | Speed | Horizontal Angle | Vertical Angle |
| :--- | :---: | :---: | :---: | :---: |
| 2D FFT | Yes | Yes | No | No |
| 3D FFT | Yes | Yes | Yes | No |
| 4D FFT | Yes | Yes | Yes | Yes |

A full 3D FFT calculates angles for **every** point on the map, although only a few contain targets. The chain above gets the same type of information more cheaply: run the 2D FFT on each antenna, add up the signal power across antennas, detect, and then calculate the angle **only where something was found**. In an example with 64 antennas, 4,096 subcarriers, and 256 symbols, the angle step is about 23% of the full 3D FFT's multiplications, and this approach avoids nearly all of it.

| Situation | Best Choice |
| :--- | :--- |
| Normal case | 2D FFT, then angle FFT on detected points |
| Very weak targets | Full 3D FFT **before** detection, because combining antennas coherently makes the target stronger |
| Drones, where height matters | Add the vertical angle as well (4D information) |
| Targets too close in angle for an FFT | MUSIC on the detected points |

**FFT angles are coarse.** A 16-column array with half-wavelength spacing has a beam about 6° wide, or roughly 28 m across at 250 m. A strong target can be located more finely than this, but it shows why MUSIC and multi-station fusion are useful.

#### Stage 2: Improve the weak spots

Add these one at a time, and only when the basic chain shows the problem:

| If You See This Problem | Try This | What It Adds | Priority |
| :--- | :--- | :--- | :--- |
| Two close targets look like one, or angles are inaccurate | **MUSIC / root-MUSIC** | Sharper angle estimates, at higher compute cost | Next |
| Beam search takes too much time | **Beam prediction from radio power + GPS** | Fewer beams to test, at low cost | Next |
| Dense or moving clutter still hides the target | **Learned clutter suppression (U-Net)** | Better cleaning in difficult scenes, but needs training | Explore later |
| Sending data between base stations uses too much capacity | **Learned compression (D-VQVAE)** | About 99% less data than sending raw signals | Explore later |

#### Stage 3: Keep these outside L1

Camera and LiDAR transformers, bird's-eye-view fusion, and foundation models can add useful information, but they typically take several milliseconds or more on a GPU. A 5G slot lasts only 0.5 ms at 30 kHz subcarrier spacing. Run them on an edge server and pass their results to L1.

**Acronyms:** CFAR = constant false alarm rate. WLS = weighted least squares. EKF = extended Kalman filter. SCNR = signal-to-clutter-plus-noise ratio. Pd / Pfa = probability of detection / false alarm. MUSIC = multiple signal classification. D-VQVAE = distributed vector-quantized variational autoencoder.

*Next: [Section 7.2](#72-l1-sensing-algorithms) gives the evidence and limits of each sensing algorithm, [Section 7.5](#75-kpis-for-performance-and-efficiency) defines the KPIs, and [Section 7.6](#76-suggested-simulation-plan) turns this into experiments.*

### 7.2 L1 Sensing Algorithms

| Algorithm | Complexity | Reported Evidence | Strengths | Limits | KPIs to Check | L1 Fit |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **2D FFT / periodogram** | `O(MN log N + MN log M)` per antenna or beam | Used for delay-Doppler in [BS-UE fusion](https://arxiv.org/abs/2509.12646), [camera-assisted ISAC](https://arxiv.org/abs/2605.22090), and cell-free baselines | Fast, parallel, robust | Resolution set by bandwidth and observation time; sidelobes | Range/velocity RMSE, resolution, sidelobe level | High |
| **Angle FFT / 3D FFT** | Full 3D FFT adds `O(MNA log A)`; on detected points only, `O(A log A)` each | [SynthSoM](https://arxiv.org/abs/2501.07459) uses a 3D FFT with CFAR to create its radar point clouds | Simple and parallel; the full version also strengthens weak targets | Coarse angles with small arrays; the full version needs a large memory buffer | Angle RMSE, angle resolution, Pd for weak targets, memory | High |
| **CFAR detection** | About linear in range-Doppler cells | [Chalmers survey](https://research.chalmers.se/publication/551083/file/551083_Fulltext.pdf): cell-averaging and ordered-statistics CFAR suit extended targets and clutter | Controls false alarms without training | Degrades when noise assumptions fail; several detections per extended target | Pd, Pfa, ROC curve | High |
| **MUSIC (angle)** | About `O(A³)` plus grid search | Used for angle in [BS-UE fusion](https://arxiv.org/abs/2509.12646) | Resolves closely spaced targets | Biased with coherent multipath; needs the number of targets | Angle RMSE versus CRLB, resolution probability | Medium-High |
| **2D-rootMUSIC clutter suppression [E]** | Avoids the 2D-MUSIC grid search | [2511.01599](https://arxiv.org/abs/2511.01599): lower bistatic velocity RMSE than background subtraction, with no clutter reference needed. *Ideal* background subtraction had better angle accuracy | Works from the live signal | Tested on static clutter, 12 × 12 antennas, 28 GHz | SCNR, angle/velocity/range RMSE | Medium-High |
| **Kronecker-separable clutter estimation [E]** | Lower, since space and time are handled separately | [2601.05032](https://arxiv.org/abs/2601.05032): suppresses clutter with non-zero Doppler and tolerates moderate model mismatch | Covers moving clutter; also models channel aging | Relies on near-separable clutter | SCNR, range-angle/range-velocity map quality, channel estimation NMSE | High |
| **Rolling-median high-pass filter** | Low | [2610.40586](https://arxiv.org/abs/2610.40586): best classical filter in most cases; normalized success 25.7-90.0% | Very simple | Drops sharply in dense, dynamic clutter | Success rate, Pd | High (baseline) |
| **Residual U-Net clutter suppression** | GPU/accelerator inference | Same paper: 62.8-94.2% in the same cases | Much stronger in hard clutter | Simulated data; needs training and generalization tests | Success rate, position error, latency | Medium |
| **Successive interference cancellation** | `O(MN log N + MN log M)` | [2507.20942](https://arxiv.org/abs/2507.20942): better BER, EVM, and radar SINR; tested at 3.68 GHz | Helps communication *and* sensing | Needs good reconstruction of the cancelled signal | BER, EVM, image SINR | High |
| **Deep unfolding** | Fixed number of iterations | [DL survey](https://arxiv.org/abs/2509.06968) and [Chalmers survey](https://research.chalmers.se/publication/551083/file/551083_Fulltext.pdf): fewer parameters and less training data than black-box networks | Predictable latency, keeps model structure | Needs a good underlying algorithm | Loss versus full algorithm, iterations, latency | Medium-High |

The normalized success rate is the share of trials with position error below 10 m, relative to a reference method that knows the clutter.

### 7.3 Multi-Node and Sensor Fusion Algorithms

| Algorithm | Fusion Level | Reported Evidence | Cost | KPIs to Check | L1 Fit |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Weighted/iterative least squares** | Parameter | [2509.12646](https://arxiv.org/abs/2509.12646): 38% lower position RMSE than BS-only sensing, plus full 2D velocity (one scenario, 3 targets) | Very low; small reports | Position/velocity RMSE, convergence, association errors | High |
| **EKF fusion** | State | [2503.24253](https://arxiv.org/abs/2503.24253): ISAC + IMU average error 5.6 cm versus 8.2 cm ISAC-only (indoor, 27.4 GHz, measured) | Very low | Track RMSE, 90th percentile error | High |
| **DNN fusion** | State | Same paper: 3 cm average error, but trained at the test site | Low-medium | As above, plus performance at unseen sites | Medium |
| **Voting (n-out-of-K)** | Decision | [2208.07592](https://arxiv.org/abs/2208.07592): models fusion accuracy and picks which nodes sense or communicate | Minimal | Fused Pd/Pfa, communication SINR | High |
| **D-VQVAE** | Compressed signal | [2602.20319](https://arxiv.org/abs/2602.20319): 82 kbit instead of 67 Mbit per update, with better accuracy than MUSIC and compressed-sensing baselines | 1.2M-parameter encoder per node, but a 206M-parameter central decoder; up to 24 ms decoding per batch of 20 (GPU) | RMSE versus fronthaul bits, encoder latency | Medium |
| **Graph attention (mirror-GAT)** | Signal + network control | [2507.06612](https://arxiv.org/abs/2507.06612): close to the larger dynamic-graph model at lower complexity | Medium | Position/velocity RMSE, sum rate, robustness to imperfect channel knowledge | Low-Medium (better for network optimization) |
| **Mixture-of-experts (MoE)** | Feature | [2512.01750](https://arxiv.org/abs/2512.01750): adapts to sensor quality; the sparse version runs only selected experts | Reduced by sparsity | Accuracy under sensor failure, active experts | Low |
| **Over-the-air pooling** | Feature | [2302.09771](https://arxiv.org/abs/2302.09771): about 10x lower air latency than digital transmission in some settings | Needs tight synchronization | Inference accuracy, air latency | Low (research) |

**Choosing a fusion level:** the [network-level ISAC survey](https://arxiv.org/abs/2505.01295) notes that coherent fusion offers the best performance but needs network-wide phase synchronization, while non-coherent fusion relaxes timing. Start with non-coherent, parameter-level fusion. It also matches Level C reporting (see [Section 6.3](#63-where-fusion-happens)).

### 7.4 Sensing-Assisted Beam Management

| Method | Reported Accuracy | Compute / Latency | Lesson for L1 |
| :--- | :--- | :--- | :--- |
| **mmWave power only** ([2601.01033](https://arxiv.org/abs/2601.01033)) | Top-1 60%, Top-5 98% | Light CNN/MLP | A strong baseline |
| **mmWave power + GPS** (same) | Top-1 61%, Top-5 98% | Most latency-efficient | The authors' recommended default |
| **All five modalities** (same) | Top-1 52%, Top-5 94% | Higher | **More sensors can reduce accuracy** if fused poorly |
| **AMBER, beam index + GPS** ([2512.11331](https://arxiv.org/abs/2512.11331)) | Top-1 58.8% | 0.077 GFLOPs, 8.0 ms | Best efficiency |
| **AMBER, all modalities** (same) | Top-1 64.2% | 47.3 GFLOPs, 22.6 ms | +5.3 points for about 600x the FLOPs |
| **BEV fusion** ([2604.05668](https://arxiv.org/abs/2604.05668)) | 86.5% distance-based accuracy | 1,172 GFLOPs, 20.8 ms (NVIDIA H100) | Suited to an edge server, not L1 |
| **Occlusion-aware transformer** ([2603.25799](https://arxiv.org/abs/2603.25799)) | Top-3 86.5%, position RMSE 1.33 m | Not compared here | Little beam gain over camera-only (86.0%), but better blockage and position estimates |
| **Camera-assisted beam search** ([2605.22090](https://arxiv.org/abs/2605.22090)) | Lower angle RMSE than echo-only and Kalman methods | 71% less beam-steering overhead | Useful for UAV acquisition |

**Timing check:** an NR slot lasts 0.5 ms at 30 kHz subcarrier spacing and 0.125 ms at 120 kHz. The 8-23 ms models above therefore cannot run once per slot. Use them to *prepare* beam candidates every few tens of milliseconds, while L1 handles fast tracking.

### 7.5 KPIs for Performance and Efficiency

**Sensing performance**

| KPI | How to Measure | Starting Target | Applies To |
| :--- | :--- | :--- | :--- |
| Detection probability (Pd) | Detected true targets / all true targets | ≥ 95% | FFT, CFAR, clutter suppression, fusion |
| False alarm, Type 1 | Share of target-free drops with any detection | ≤ 5% | CFAR, fusion |
| False alarm, Type 2 | Detections matching no target / all detections, averaged over drops | ≤ 5% | CFAR, association, fusion |
| Position error (90th percentile) | Horizontal and vertical error after association | ≤ 10 m (5G UAV study) | Estimation, fusion, tracking |
| Velocity error (90th percentile) | Error versus true velocity | ≤ 5 m/s (5G UAV study) | Doppler estimation, fusion |
| Angle RMSE | Horizontal and vertical angle error after association | Compare methods | Angle FFT, MUSIC |
| RMSE versus CRLB | Gap to the theoretical bound across SNR | As small as possible | FFT, MUSIC, learned estimators |
| SCNR gain | Signal-to-clutter-plus-noise ratio, after minus before (dB) | Compare methods | Clutter suppression |
| Track quality | OSPA/GOSPA, track loss, ID switches | Compare methods | Tracking |

Numeric targets follow TR 38.765 (see [Section 6.5](#65-performance-targets-for-evaluating-fusion)). OSPA/GOSPA are common tracking metrics, not taken from the papers above.

**Fusion benefit**

| KPI | How to Measure | What It Shows |
| :--- | :--- | :--- |
| Fusion gain | `1 - RMSE_fused / RMSE_best_single_node` | Whether fusion beats the **best** single node, not just the average |
| Marginal gain per node or sensor | KPI change when one input is added | Whether the extra input is worth its cost |
| Robustness | KPI loss with a missing node, sensor failure, or timing error | Behavior in real deployments |
| Association accuracy | Correctly matched detections / all matches | A frequent hidden cause of fusion errors |

**L1 efficiency**

| KPI | How to Measure | Why It Matters |
| :--- | :--- | :--- |
| Compute | Operations per sensing update (GMACs or FLOPs) | Sizing of L1 hardware |
| Latency | Mean **and** 99th percentile, on stated hardware | Real-time feasibility |
| Memory | Model or covariance size, plus data buffer | Often the limit before compute |
| Fronthaul load | Bits per node per update | Decides raw, compressed, or parameter-level fusion |
| Sensing overhead | Sensing resources / total radio resources (see [Section 10.4](#104-capacity-cost)) | Cost to communication capacity |
| Communication impact | Throughput, BLER, or EVM with and without sensing | Confirms sensing does not harm users |
| Efficiency score | Accuracy gain per added GFLOP or fronthaul bit | Fair comparison of AI and classical methods |

### 7.6 Suggested Simulation Plan

**Example starting parameters** (calculated for monostatic sensing; adjust to your scenario)

| Parameter | FR1 (5G baseline) | cmWave 7 GHz (main 6G case) | cmWave 15 GHz | FR2 |
| :--- | :--- | :--- | :--- | :--- |
| Carrier / subcarrier spacing | 3.5 GHz / 30 kHz | 7 GHz / 30 kHz | 15 GHz / 60 kHz (assumed) | 28 GHz / 120 kHz |
| Bandwidth | 98.3 MHz (273 PRBs) | 200 or 400 MHz | 400 MHz | 380.2 MHz (264 PRBs) |
| Range resolution `c / 2B` | 1.53 m | 0.75 m or 0.37 m | 0.37 m | 0.39 m |
| Sensing symbols | 256, one every 0.25 ms | 256, one every 0.25 ms | 256, one every 0.125 ms | 256, one every 62.5 µs |
| Observation time | 64 ms | 64 ms | 32 ms | 16 ms |
| Velocity resolution | 0.67 m/s | 0.33 m/s | 0.31 m/s | 0.33 m/s |
| Unambiguous velocity | ±85.7 m/s | ±42.8 m/s | ±40.0 m/s | ±42.9 m/s |
| Range covered by the normal cyclic prefix | About 350 m | About 350 m | About 175 m | About 88 m |

The 7 and 15 GHz columns use the full nominal bandwidth, so guard bands will slightly reduce resolution.

Two traps to watch for: echoes beyond the cyclic prefix range cause inter-symbol interference, and a drone at 180 km/h (50 m/s) exceeds the 7, 15, and 28 GHz velocity limits above. To cover ±50 m/s, send a sensing symbol at least every 214 µs at 7 GHz, 100 µs at 15 GHz, or 53 µs at 28 GHz.

**Step-by-step experiments**

| Step | Add | Compare Against | Decide Using |
| :--- | :--- | :--- | :--- |
| 1 | One node, one target, 2D FFT + CFAR | CRLB | Pd, Pfa, RMSE versus SNR |
| 2 | **TDD pattern (DDDSU):** remove the sensing symbols that fall in uplink or guard periods | Step 1 without gaps | Ghost level and spacing, Pd, Pfa, speed error |
| 3 | TR 38.901 clutter and suppression filters | No suppression, ideal clutter removal | SCNR gain, Pd |
| 4 | Angle FFT on detected points, then MUSIC / root-MUSIC | Full 3D FFT | Angle RMSE and weak-target Pd versus run time and memory |
| 5 | 2 to 7 nodes with WLS fusion | Best single node, simple averaging | Fusion gain, fronthaul bits |
| 6 | Timing, frequency, and node position errors | Ideal synchronization | Robustness |
| 7 | EKF tracking with several moving targets | No tracking | Track quality |
| 8 | **Security attacks:** false node reports, slow drift, shared clock error, false target | Step 7 without attacks; simple average versus outlier check | Attack success rate, time to detect, largest hidden error, real targets rejected |
| 9 | One AI block (clutter **or** compression) | Best classical method from steps 3-5 | Accuracy gain per GFLOP; unseen scenarios |
| 10 | Repeat steps 1-8 at 7 GHz with a large array | 3.5 GHz and 28 GHz results | Angle RMSE versus run time, near-field error, fronthaul bits |

**How to add the TDD pattern (step 2)**

1. Number the OFDM symbols from 0. DDDSU repeats every 5 slots = **70 symbols**.
2. Place the first sensing symbol at **symbol 3**, then one every 7 symbols (3, 10, 17, ...). Starting at symbol 0 would overwrite the control channel, which normally uses the first 1-3 symbols of a slot (see [Section 10.1](#101-protecting-control-channels)).
3. Keep a sensing symbol only if it falls in the **first 52** symbols of each repeat (3 downlink slots + 6 downlink symbols in the special slot; this split is an assumption, so change it to match your network).
4. Set the removed symbols to **zero**, then run the same Doppler FFT. Do not close the gaps by joining the remaining symbols, because that gives wrong speeds.

With the parameters above, 181 of the 256 sensing symbols remain. The results to expect, without a window or noise, are:

| Result | 3.5 GHz | 7 GHz | 15 GHz | 28 GHz |
| :--- | :--- | :--- | :--- | :--- |
| Pattern repeats every | 2.5 ms | 2.5 ms | 1.25 ms | 0.625 ms |
| Ghost spacing | 17.1 m/s | 8.6 m/s | 8.0 m/s | 8.6 m/s |
| Strongest ghost vs. real target | -8.5 dB | -8.5 dB | -8.5 dB | -8.5 dB |
| Loss of signal gain | 1.5 dB | 1.5 dB | 1.5 dB | 1.5 dB |

**The starting symbol matters:** starting at symbol 0 would keep 206 symbols and give a strongest ghost of about -12 dB, but it is not realistic because it overwrites control symbols.

If your simulation does not show these ghosts, check the symbol numbering first. **Keep the TDD pattern on for all later steps.** It matters most in step 3, because strong still objects create ghosts that look like moving targets. In step 5, also try *different* patterns per node and check whether fusion rejects the ghosts. For more tests, see [Section 8.10](#810-waveform-and-tddfdd-pattern-tests).

**Before steps 5-7:** read [Section 9](#9-practical-sensor-fusion-design) on node placement, matching, alignment errors, and late reports. These choices often affect the result more than the fusion algorithm.

**How to add the security attacks (step 8)**

Use 5 nodes, and add one attack at a time:

1. **One bad node:** shift its reported position by 10 m, then 50 m.
2. **Slow drift:** let the shift grow slowly, for example by 0.5 m per second. Record how large it gets before an alarm.
3. **Shared error:** shift *all* nodes by the same amount, as a false common time or position source could.
4. **False target:** add an echo that moves smoothly at one node only, then consistent echoes at two nodes.

Run each attack with a simple average (or equal-weight WLS) and with an outlier check, and always include runs **without** an attack to count false alarms.

**Quick check:** with 5 nodes and 3 m error per axis, one node wrong by 50 m should give an RMS position error of about 10 m with a simple average and about 2 m with an outlier check. This applies to single position reports, before tracking. If all nodes are shifted together, the outlier check should *not* help. If it does, the shared error was not added correctly. For the full list of tests and defenses, see [Section 8.12](#812-sensor-fusion-security-tests).

**For trustworthy results:** use the same channel drops for every algorithm, report confidence intervals, include drops without targets, and test AI models on scenarios not used in training.

### 7.7 cmWave (7-15 GHz) Considerations

cmWave sits inside the 7-24 GHz range often called **FR3** or the *upper mid-band*. Most papers in this guide use other bands, so cmWave needs separate attention. It is a strong 6G sensing candidate: at 400 MHz, 7 GHz matches the range resolution of FR2 while keeping about four times the range inside the cyclic prefix.

**3GPP status:** the 5G NR sensing study (TR 38.765) uses about 4 GHz, with 30 GHz optional. The 6G studies add cmWave: [TR 38.914](https://www.3gpp.org/dynareport/38914.htm) lists deployments around 7 and 15 GHz, and the draft [TR 38.760-1](https://www.3gpp.org/dynareport/38760-1.htm) includes around 7 GHz in its sensing evaluations.

**3GPP settings for 7 GHz UAV sensing** (draft TR 38.760-1 V1.0.0, Table A.8-3, urban macro)

| Parameter | Value |
| :--- | :--- |
| Waveform / subcarrier spacing | CP-OFDM as starting point / 30 kHz, normal cyclic prefix |
| Bandwidth | 200 or 400 MHz (UE transmission up to 200 MHz) |
| Layout | 500 m inter-site distance, 7 sites x 3 sectors, 25 m base station height |
| Base station power | 46 dBm per 20 MHz, scaling with bandwidth up to 56 dBm |
| Base station noise figure | 5 dB |
| Antenna options | 768 elements / 128 TXRUs, 1024 / 256, or 2048 / 512 |

**What changes for the algorithms**

| Topic | Why cmWave Is Different | Suggested Approach | KPIs to Check |
| :--- | :--- | :--- | :--- |
| **Angle estimation** | 128-512 digital channels: full MUSIC eigendecomposition scales as `O(A³)`, so 512 channels cost about 512x more than 64 | Angle FFT on detected points first, then MUSIC in a small beamspace or subarray; avoid a full 3D/4D FFT unless weak targets need it | Angle RMSE versus run time and memory |
| **Near field** | The far-field boundary `2D²/λ` is about 37, 62, and 93 m for the three arrays above, so nearby targets see curved wavefronts | Joint angle-distance estimation for close targets; [2603.27726](https://arxiv.org/abs/2603.27726) proposes a reduced-size compressed-sensing dictionary and regions where simpler MUSIC models still work | Position RMSE versus distance, dictionary size |
| **Beam squint** | Wide bandwidth and large arrays shift the beam across frequency; see the [FR3 ISAC overview](https://arxiv.org/abs/2605.18120) | Per-subband beamforming or digital compensation | Angle bias across the band |
| **Fast targets** | Shorter wavelength than 3.5 GHz halves the velocity limit | Denser sensing symbols, or Doppler ambiguity resolution | Velocity RMSE, ambiguity rate |
| **Multiband fusion** | FR3 spectrum is fragmented, and target reflections change with frequency | Compare coherent and non-coherent fusion across bands | Range RMSE, ghost target rate, phase coherence |
| **Data load** | More antennas and bandwidth raise fronthaul load | Reduce to beamspace, or send Level C detections | Bits per node per update |

**cmWave evidence for fusion**

| Paper | Method | Reported Result | Lesson |
| :--- | :--- | :--- | :--- |
| [2510.03055](https://arxiv.org/abs/2510.03055) | Compressed sensing with ADMM across 7 and 10 GHz | Delay RMSE 34% and 41% lower than using 7 or 10 GHz alone (simulation, one power level) | **Band fusion** can help, not only node fusion |
| [2510.03787](https://arxiv.org/abs/2510.03787) | Coherent multiband sensing | Measured how target reflections vary with frequency; proposes an algorithm to reduce artifacts from band gaps | Check phase coherence before fusing bands coherently |
| [2607.10549](https://arxiv.org/abs/2607.10549) | SCOPE: multistatic, multiband localization without cross-band phase coherence | Sub-meter error with 90% probability at -5 dB SNR (simulation) | A robust alternative when coherence is weak; moving targets are future work |
| [2411.12888](https://arxiv.org/abs/2411.12888) | Indoor measurements at 6.5 and 8.75 GHz, MUSIC delay refinement | The target added distinguishable paths at 6.5 GHz; 8.75 GHz saw more blockage | Bands behave differently even when close together |
| [2510.00257](https://arxiv.org/abs/2510.00257) | cmWave channel sounder with 400 MHz bandwidth | 2.5 ns delay resolution; full 360° scan in under 0.9 ms | A route to real validation data |

**Recommendation:** keep the same baseline chain (clutter suppression → 2D FFT → CFAR → angle FFT → WLS → EKF) and use **7 GHz as the main 6G case**, with 3.5 GHz as the 5G baseline and 28 GHz for comparison. Add beamspace MUSIC first, then near-field and multiband fusion as separate studies.

**Data gap:** the public multimodal results above mostly use 60 GHz data, so do not assume AI models trained on them will transfer to cmWave. TR 38.901 clause 7.9 simulations are the practical starting point.

<sub>Far-field distances, velocity limits, and scaling factors are calculated for this guide. The algorithm suggestions are engineering judgment, not 3GPP requirements.</sub>

### 7.8 Algorithms Covered in Each Paper

| Topic | Paper | Main Algorithms |
| :--- | :--- | :--- |
| Multimodal ISAC | [Cloud-Edge-Terminal framework](https://arxiv.org/abs/2506.22507) | Decoder-only transformer, semantic communication, multi-agent modes |
| | [Camera-cooperative UAV sensing](https://arxiv.org/abs/2605.22090) | Cross-attention alignment, hierarchical beam scan, range-Doppler FFT |
| | [Multimodal MoE](https://arxiv.org/abs/2512.01750) | Dense and sparse mixture-of-experts |
| | [SIMAC](https://arxiv.org/abs/2503.08726) | Cross-attention fusion, joint source-channel coding, LLM-based encoder |
| | Beam prediction: [2309.11811](https://arxiv.org/abs/2309.11811), [2604.05668](https://arxiv.org/abs/2604.05668), [2512.11331](https://arxiv.org/abs/2512.11331), [2603.25799](https://arxiv.org/abs/2603.25799), [2601.01033](https://arxiv.org/abs/2601.01033) | CNN + transformer, BEV fusion, masked transformer, multi-task transformer, CNN/MLP |
| Cooperative RF | [BS-UE fusion](https://arxiv.org/abs/2509.12646) | MUSIC, periodogram, iterative weighted least squares |
| | [Multi-point ISAC](https://arxiv.org/abs/2208.07592) | CNN on spectrograms, optimal voting |
| | [Cell-free D-VQVAE](https://arxiv.org/abs/2602.20319) | Distributed VQ-VAE; MUSIC and compressed-sensing baselines |
| | [Graph learning](https://arxiv.org/abs/2507.06612) | Dynamic graph attention, mirror-GAT, 3D-CNN |
| | [ISAC + inertial fusion](https://arxiv.org/abs/2503.24253) | Two-stage DNN, EKF baseline |
| | Overviews: [2405.06305](https://arxiv.org/abs/2405.06305), [2505.01295](https://arxiv.org/abs/2505.01295) | CoMP, coordinated beamforming, MUSIC, maximum likelihood localization |
| Foundation models | [WMFM](https://arxiv.org/abs/2512.23897), [physics-guided model](https://arxiv.org/abs/2602.04016) | Contrastive learning, masked autoencoder transformer |
| | Survey: [2601.03181](https://arxiv.org/abs/2601.03181) | Multimodal foundation models for prediction and control |
| Edge learning | [2512.03374](https://arxiv.org/abs/2512.03374), [2302.09771](https://arxiv.org/abs/2302.09771), [2508.15185](https://arxiv.org/abs/2508.15185) | Vertical/over-the-air federated learning, alternating optimization, AirPooling |
| Datasets | [SynthSoM](https://arxiv.org/abs/2501.07459), [Great-X](https://arxiv.org/abs/2507.08716), [MM-Fi](https://arxiv.org/abs/2305.10345) | 3D FFT + CFAR, knowledge distillation, least-mean-square fusion weights |
| | [Multimodal-Wireless](https://arxiv.org/abs/2511.03220), [SiGMA](https://arxiv.org/abs/2611.20665) | GPT-2-based beam prediction, ray-traced data generation |
| AI/ML surveys | [2509.06968](https://arxiv.org/abs/2509.06968), [Chalmers](https://research.chalmers.se/publication/551083/file/551083_Fulltext.pdf), [2208.02157](https://arxiv.org/abs/2208.02157), [2306.14143](https://arxiv.org/abs/2306.14143) | CNN, LSTM, autoencoders, reinforcement learning, deep unfolding, EKF |
| ISAC surveys | [2504.06830](https://arxiv.org/abs/2504.06830), [2611.01521](https://arxiv.org/abs/2611.01521) | 2D FFT, MUSIC, compressed sensing, Kalman filtering, AI for joint sensing, communication, and computation |
| Added for L1 | [2511.01599](https://arxiv.org/abs/2511.01599) **[E]**, [2601.05032](https://arxiv.org/abs/2601.05032) **[E]**, [2610.40586](https://arxiv.org/abs/2610.40586), [2507.20942](https://arxiv.org/abs/2507.20942) | Clutter suppression, interference cancellation |
| Added for cmWave | [2510.03055](https://arxiv.org/abs/2510.03055), [2510.03787](https://arxiv.org/abs/2510.03787), [2607.10549](https://arxiv.org/abs/2607.10549), [2603.27726](https://arxiv.org/abs/2603.27726), [2411.12888](https://arxiv.org/abs/2411.12888), [2605.18120](https://arxiv.org/abs/2605.18120), [2510.00257](https://arxiv.org/abs/2510.00257) | ADMM compressed sensing, multiband aggregation, SCOPE localization, near-field MUSIC, channel measurement |

**Not assessed:** three papers in Sections 2 and 3 (environment reconstruction, the 6G cooperative sensing field trial, and multi-base localization fusion) were not reviewed because an arXiv full text was not found by title search.

---

## 8. OTA Testing Guide for ISAC

Simulation (Section 7) shows whether an algorithm works in theory. **Over-the-air (OTA) testing** shows whether the real product works: antennas, radio hardware, calibration, and software together. Nothing is connected by cable to the antenna; the signal travels through the air, as it does in the field.

**Status, checked December 2026:** no 3GPP conformance test for sensing was found. The base station specifications [TS 38.104](https://www.3gpp.org/dynareport/38104.htm) (V20.1.0) and [TS 38.141-2](https://www.3gpp.org/dynareport/38141-2.htm) (V20.1.0) do not mention sensing, and a draft December 2026 status report for the NR ISAC work item lists no performance or testing part. **This section is therefore a practical guide, not a standard.** Test limits marked *example* are suggestions to adapt.

### 8.1 The Basic Idea

A communication test asks, "Was the data received correctly?" A sensing test asks, "Did the base station report the *right object* in the *right place*?" That requires a target with a **known true answer**.

In a lab, a **radar target simulator (RTS)** plays the target. It receives the base station's signal, changes it as a real object would, and sends it back:

```mermaid
flowchart LR
    B["ISAC base station<br/>(device under test)"] -->|sensing signal| R["Radar target simulator"]
    R -->|"artificial echo"| B
    B -->|"reported target"| C["Compare"]
    T["Known true values"] --> R
    T --> C
    C --> P["Pass / fail and KPIs"]
```

| To Imitate | The Simulator Changes | Example at 7 GHz |
| :--- | :--- | :--- |
| Distance | Delay | 500 m = 3.34 µs round trip |
| Speed | Frequency (Doppler shift) | 50 m/s towards the base station = 2.3 kHz |
| Size (radar cross-section, RCS) | Signal strength | Small drone = -12.8 dBsm on average (TR 38.901) |
| Direction | Which antenna or probe the echo comes from | 10° left of center |

### 8.2 Four Test Stages

Move to the next stage only when the current one passes. Problems get harder and more expensive to find at each stage.

| Stage | Setup | What It Proves | What It Cannot Show |
| :--- | :--- | :--- | :--- |
| **1. Conducted** (cable) | Base station antenna ports → phase/amplitude network → RTS | Algorithms, timing, and receiver work | Real antenna behavior; not possible without antenna ports |
| **2. OTA in a chamber** | Anechoic chamber + RTS | The complete radio works, repeatably | Real clutter and weather |
| **3. Controlled outdoor** | Test site + drone with accurate GNSS | Real propagation and clutter | Every deployment situation |
| **4. Field trial** | Live network, several base stations | Fusion, coverage, and coexistence with users | Exact repeatability |

### 8.3 Choosing a Chamber Method

The base station must see a flat wavefront, as if the target were far away. The usual far-field distance is `2D²/λ`, which reaches **about 37 to 93 m for the 7 GHz arrays in [Section 7.7](#77-cmwave-7-15-ghz-considerations)**. That is too long for most chambers, so compact methods matter.

| Method | How It Works | Best For | Watch Out For |
| :--- | :--- | :--- | :--- |
| **Direct far field** | A probe placed far enough away | Small arrays | Room size |
| **Compact range (CATR)** | A curved reflector creates a flat wavefront | Large arrays, high accuracy | Cost; a single feed gives only one direction |
| **Plane wave generator (PWG)** | Many probes together form a flat wavefront | Compact multi-target tests | Probe calibration |
| **Wireless cable** | Signal processing creates cable-like links to each antenna over the air | Products without antenna ports | Needs a well-conditioned probe-to-antenna matrix |

[TR 37.941](https://www.3gpp.org/dynareport/37941.htm) describes anechoic chamber, compact range, near-field, and plane wave methods and their measurement uncertainty for *communication* tests. These are a good starting point for sensing tests.

**Published ISAC examples**

| Paper | Method | Reported Result |
| :--- | :--- | :--- |
| [2510.15457](https://arxiv.org/abs/2510.15457) | Conducted, phase/amplitude matrix + RTS | Two drones emulated; power error up to 0.9 dB |
| [2603.10629](https://arxiv.org/abs/2603.10629) | Wireless cable, 3.5 GHz, 40 MHz | Two moving drones; angle error up to 1°, power error up to 1.2 dB |
| [2609.39180](https://arxiv.org/abs/2609.39180) | Plane wave generator, 3 GHz | Works at 1.6 m instead of 7.2 m; angle within 1°, delay within 2.4 ns, speed within 0.15 m/s |
| [2609.15153](https://arxiv.org/abs/2609.15153) | Cylindrical compact range, 2-4 GHz | Closely spaced targets within ±10° in azimuth |

No 7 GHz example was found in this search, so plan extra time to validate a cmWave setup.

### 8.4 Basic Radio Checks Before Sensing

Check the radio first. If the beam points the wrong way or the power is low, every sensing result will be wrong, and the cause will be hard to find later.

| Check | What It Means | How It Affects Sensing | Existing Method to Reuse |
| :--- | :--- | :--- | :--- |
| **EIRP** | Power radiated in the beam direction | Low EIRP shortens detection range | TS 38.141-2, clause 6.2 |
| **TRP** (total radiated power) | Power radiated in all directions together | Confirms total output power | TS 38.141-2, clause 6.3 |
| **Beam pointing** | Actual versus commanded direction | A 1° error moves a target at 500 m by 8.7 m | Compare the measured beam peak with the command |
| **Beam pattern** | Main beam width and sidelobes | Sidelobes create false targets in wrong directions | Near-field scan or compact range (TR 37.941) |
| **Receiver sensitivity (EIS)** | Weakest signal received correctly | Shows receiver health, but is **not** sensing sensitivity | TS 38.141-2, clauses 7.2 and 7.3 |
| **Frequency error** | Offset from the correct carrier | Matters most when transmitter and receiver use different clocks | TS 38.141-2, clause 6.6.2 |
| **Gain and phase between antennas** | Match across the array | Mismatch causes angle errors | Array calibration, checked across the scan range |

These clauses were written for *communication* signals. Repeat the EIRP, beam pointing, and beam pattern checks with the **actual sensing signal**, at the center and edges of the scan range, and at the lowest, middle, and highest frequency. The last step reveals beam squint.

**Why EIS is not enough:** EIS checks whether data is decoded. Sensing combines many symbols, so it can detect echoes far weaker than a decodable signal. Measure sensing sensitivity separately (step 7 in [Section 8.5](#85-step-by-step-chamber-test)).

### 8.5 Step-by-Step Chamber Test

These steps are for one base station that both transmits and receives. For two nodes, see [Section 8.7](#87-bistatic-sensing-tests); for phones and other devices, see [Section 8.8](#88-ue-based-sensing-tests).

1. **Define the test.** Choose the target type, distance, speed, angle, and pass limits.
2. **Calibrate the chamber.** Measure path loss, probe positions, and the flatness of the wavefront.
3. **Calibrate the simulator.** Its own internal delay adds false distance: **1 ns of round-trip error = 15 cm**.
4. **Measure the empty chamber.** Run sensing with the simulator off. Any detection is a false alarm caused by the chamber or by the base station's own signal.
5. **Test one still target.** Check distance, angle, and signal strength.
6. **Add movement.** Check speed, including values near the maximum unambiguous velocity.
7. **Find the limits.** Weaken the echo until detection falls below target. This gives **sensing sensitivity**.
8. **Add a second target.** Move the two closer until they merge. This gives **resolution**.
9. **Add clutter and interference.** Use strong static echoes and signals from another cell.
10. **Turn on data traffic.** Check that sensing and communication work together.
11. **Repeat and report.** Record settings, software version, temperature, and uncertainty.

**Setting the simulator correctly**

- **Delay:** set only the *remaining* distance. For a 500 m target with the simulator 10 m away, add the delay for 490 m, minus the simulator's internal delay.
- **Shortest target distance:** it cannot be less than the chamber distance plus the simulator's internal delay.
- **Echo strength:** a real echo loses `(4π)³R⁴ / (λ²σ)` between isotropic antennas (`R` = distance, `σ` = RCS). For a small drone at 500 m and 7 GHz, that is **about 181 dB**. The path to and from a simulator 10 m away loses only about 139 dB, so the simulator must supply the remaining difference, including its antenna gains.

### 8.6 What to Measure

| Test Case | KPI | Example Limit | Common Cause of Failure |
| :--- | :--- | :--- | :--- |
| Empty chamber | False alarm, Type 1 | ≤ 5% | Self-interference, chamber reflections |
| Single target | Detection probability | ≥ 95% | Low power, wrong threshold |
| Distance and speed | 90th percentile error | ≤ 10 m, ≤ 5 m/s | Timing offset, Doppler ambiguity |
| Angle | Error across the scan range | Set by position target* | Antenna phase calibration, beam squint |
| Sensitivity | Weakest echo at 95% detection | Compare with link budget | Noise figure, processing loss |
| Resolution | Smallest separable spacing | Near theory (`c/2B` for distance) | Windowing, phase noise |
| Dynamic range | Weak target beside a strong one | Compare designs | Sidelobes, receiver saturation |
| Self-interference | Isolation between transmit and receive | 65 or 80 dB (TR 38.765 assumptions) | Antenna coupling |
| Sensing + data | Throughput and EVM change | Set by operator needs | Resource sharing, leakage |
| Stability | Error over time and temperature | Compare designs | Oscillator and phase drift |

<sub>*A 1° angle error means about 4.4 m sideways at 250 m and 8.7 m at 500 m. Detection, false alarm, distance, and speed limits follow the TR 38.765 study objectives.</sub>

**How many repetitions?** A few successes prove little. To show 95% detection with 95% confidence, you need **59 successes in a row with no miss**. To *estimate* a rate near 95% within ±2 points, you need about **460 independent trials**. The same numbers apply to a 5% false alarm limit.

### 8.7 Bistatic Sensing Tests

In **monostatic** sensing, one base station transmits and receives. In **bistatic** sensing, one transmits and *another* receives. Bistatic operation avoids most self-interference, but adds a new problem: the two nodes must agree on time and frequency.

```mermaid
flowchart LR
    A["Base station A<br/>(transmits)"] -->|sensing signal| R["Radar target simulator"]
    R -->|"artificial echo"| B["Base station B<br/>(receives)"]
    A -->|"direct path<br/>(known delay)"| B
```

| Topic | Monostatic | Bistatic |
| :--- | :--- | :--- |
| Measured distance | Base station to target | Total path: transmitter → target → receiver |
| Possible target positions | A circle around the node | An ellipse around both nodes, so angle or a third node is needed |
| 1 ns timing error | 15 cm distance error | 30 cm error in *total path* |
| Clock | Shared inside one unit | Separate clocks: offset and drift must be tested |
| Main strong unwanted signal | Self-interference | Direct path from the transmitter |

**Worked example at 7 GHz:** the nodes are 500 m apart. The target is 400 m from the transmitter and 300 m from the receiver.

- **Simulator delay:** the echo travels 700 m and the direct path 500 m. The echo must arrive **667 ns after the direct path**.
- **Signal levels:** the direct path loses about 103 dB and a small-drone echo about 175 dB (isotropic antennas, -12.8 dBsm). The echo is about **71 dB weaker**, so dynamic range is critical.
- **Geometry loss:** the angle at the target is 90°. Range resolution at 200 MHz becomes 1.06 m instead of 0.75 m, and the largest Doppler shift at 50 m/s falls from 2.3 to 1.65 kHz.
- **Clock error:** a frequency error of 0.01 ppm (70 Hz) looks like a target speed of about 2 m/s.

**Test steps**

1. Connect both nodes to one shared clock and test a single target. This is the best-case reference.
2. Switch to each node's normal synchronization and repeat. The difference is the **cost of synchronization**.
3. Add known time and frequency offsets, and check that the receiver corrects them using the direct path.
4. Weaken, then block, the direct path. Check whether synchronization survives.
5. Move the target towards the line between the nodes. Range and speed information disappears there, so record where detection fails.
6. Swap the transmitter and receiver. The results should agree, apart from known hardware differences.

[2601.15733](https://arxiv.org/abs/2601.15733) explains these problems, including using a fixed reference path for over-the-air synchronization. Its results are simulated, not measured. A target's bistatic RCS also differs from its monostatic RCS; [2407.13749](https://arxiv.org/abs/2407.13749) describes a facility built to measure it.

### 8.8 UE-Based Sensing Tests

Here the **UE** (phone, vehicle, robot, or fixed router) transmits the sensing signal, receives the echo, or both. UEs add viewpoints that base stations do not have, but they are harder to test: they are small, they move, and people hold them.

**Status, checked December 2026:** in Release 20, the 5G sensing architecture ([TS 23.137](https://www.3gpp.org/dynareport/23137.htm)) uses only the gNB as Sensing Entity. UE sensing is being studied for 6G in the draft [TR 38.760-1](https://www.3gpp.org/dynareport/38760-1.htm). No UE sensing conformance test was found, so this is also a practical guide.

#### Four UE Sensing Modes

| Mode | Transmits | Receives | Device Under Test | Main Difficulty |
| :--- | :--- | :--- | :--- | :--- |
| **UE monostatic** | UE | Same UE | UE | Self-interference in a small device |
| **Downlink bistatic** | Base station | UE | UE receiver | UE clock, position, and processing power |
| **Uplink bistatic** | UE | Base station | Base station receiver + UE signal | Low UE power, unknown UE position |
| **UE to UE** | UE 1 | UE 2 | Both UEs | Two moving devices with independent clocks |

**Where to start:** uplink bistatic, with a **fixed UE at a known position**. The sensing processing stays in the base station, and a standard 5G modem has already been used this way (see the examples below).

#### Why a UE Is Different From a Base Station

| Topic | Draft 6G Study Assumption (TR 38.760-1) | What It Means for Testing |
| :--- | :--- | :--- |
| **Antenna isolation** | UE: 10, 15, 20, or 40 dB (40 dB not for FR1 handhelds). Base station near 7 GHz: 65 or 80 dB | Self-interference is the first thing to measure |
| **UE position error** | σ = 0.5 m per axis | Shifts the target position |
| **UE direction error** | σ = 2° per axis | About 1.7 m sideways at 50 m and 3.5 m at 100 m |
| **UE speed error** | σ = 0.5 m/s per axis | Adds to the target speed error |
| **Remaining timing error** | σ = 5 ns with a base station, 10 ns between UEs | 1.5 m and 3 m of total path |
| **Remaining frequency error** | Up to ±0.05 ppm with a base station, ±0.1 ppm between UEs | At 7 GHz, looks like about 7.5 m/s and 15 m/s of target speed, or more |

<sub>These are the study's "with error" options; its baseline assumes ideal values. The right column is calculated for this guide.</sub>

**Worked example, UE monostatic:** the study limits transmit power when sending and receiving at the same time to `receiver saturation power + isolation`, with saturation at -20 dBm. With 15 dB isolation, the UE may transmit only **-5 dBm** instead of a typical 23 dBm. Those 28 dB cut the detection range to about **one fifth**. With 40 dB isolation, it could transmit 20 dBm.

#### Test Setup

```mermaid
flowchart LR
    G["Base station or<br/>base station emulator"] -->|"direct path"| U["UE on a<br/>rotating positioner"]
    G -->|sensing signal| R["Radar target simulator"]
    R -->|"artificial echo"| U
    U -->|"sensing report"| C["Compare with<br/>known truth"]
```

The diagram shows **downlink bistatic**. For the other modes:

- **Uplink bistatic:** reverse the arrows; the base station makes the report.
- **UE monostatic:** the simulator receives from the UE and returns the echo to the same UE.
- **UE to UE:** replace the base station with a second UE.

The **positioner** turns the UE to known angles, because people hold a phone in any direction.

#### Step-by-Step UE Test

1. **Check the radio.** Measure total radiated power (TRP) and total radiated sensitivity (TRS). For FR1, reuse [TR 38.834](https://www.3gpp.org/dynareport/38834.htm) and [TS 38.161](https://www.3gpp.org/dynareport/38161.htm); for FR2, start from [TS 38.521-2](https://www.3gpp.org/dynareport/38521-2.htm). FR1 ends at 7.125 GHz, so higher cmWave bands need an adapted method.
2. **Measure self-interference** (UE monostatic only) with no target, in free space and with a hand phantom. A hand close to the antenna changes the isolation.
3. **Test one still target with a fixed UE** at a known position. This is the best-case reference.
4. **Rotate the UE** through many directions. Report the median *and* the worst directions, not only the best one.
5. **Add a hand or body phantom** and repeat. Compare detection range and angle error with free space.
6. **Add clock error**, then check that the receiver corrects it using the direct path.
7. **Add UE position and direction errors** from the table above.
8. **Move the UE.** At 7 GHz, walking at 1.5 m/s shifts still objects by up to 35 Hz (bistatic) or 70 Hz (monostatic), so clutter can look like a moving target. Check that the UE's own motion is removed.
9. **Run a long test** with data traffic. Record battery use, temperature, and whether performance drops when the UE gets hot.
10. **Test several UE models.** Antennas and clocks differ, so one device does not represent all.

#### UE-Specific KPIs

Use the KPIs in [Section 8.6](#86-what-to-measure), plus these:

| KPI | How to Measure | Why It Matters |
| :--- | :--- | :--- |
| **Spherical detection coverage** | Share of UE directions with detection ≥ 95% | Users do not aim their phones |
| **Hand/body loss** | Change in sensing sensitivity with a phantom | Real use is worse than free space |
| **Error from UE position** | Target error with real minus ideal UE position | Separates sensing errors from positioning errors |
| **Own-motion error** | Speed error of a *still* target while the UE moves | Shows whether motion correction works |
| **Energy per sensing update** | Extra energy with sensing on, divided by updates | Battery life |
| **Report size and delay** | Bits and milliseconds per report | Uplink load and fusion timing |

#### Using UEs in Sensor Fusion

UEs can join the fusion tests in [Section 8.9](#89-sensor-fusion-ota-tests) as extra nodes. Add these checks:

- **Weighting:** give a UE with poor position or clock quality less weight.
- **Joining and leaving:** UEs appear, move, and disconnect. The track should survive.
- **Fusion gain:** compare base stations alone with base stations + UEs, using the same target path.
- **Wrong reports:** one faulty or dishonest UE must not break the fused result.

#### Published Examples

| Paper | What Was Done | Result | Limit |
| :--- | :--- | :--- | :--- |
| [2610.20923](https://arxiv.org/abs/2610.20923) | **Uplink bistatic**, measured: commercial 5G modem as UE (23 dBm), 3.75 GHz, 100 MHz | Walking person typically located within 0.5-1 m | Indoors, 3-6 m range, UE position known |
| [2601.03535](https://arxiv.org/abs/2601.03535) (OpenISAC) | **Downlink bistatic**, measured: software-defined radio as UE, open-source code | Small drone detected with over-the-air synchronization | Not a commercial phone |
| [2511.03837](https://arxiv.org/abs/2511.03837) | **UE-side channels**, measured at 79 GHz | Monostatic and bistatic views show low instantaneous correlation, so they may complement each other | Channel study, not a sensing test |
| [2606.20413](https://arxiv.org/abs/2606.20413) | **Base station + UE fusion**, simulated indoor factory | UEs improve localization | Simulation only |

No published chamber test of a commercial phone performing sensing was found in this search.

**Privacy:** a UE belongs to a person, and its position is personal data. Get consent from test users, and store only the data the test needs.

### 8.9 Sensor Fusion OTA Tests

Good results from each sensor do not guarantee a good fused result. Fusion OTA testing asks: **"Do all sensors describe the same target, at the same time, in the same place, and is the combined answer better?"**

#### Test Setup

Every sensor must be driven by **one common scenario**. Otherwise the test measures setup errors, not fusion.

```mermaid
flowchart TB
    S["One scenario<br/>(target path = known truth)"] --> R1["Target simulator 1"]
    S --> R2["Target simulator 2"]
    S --> V["Camera / LiDAR scene<br/>(injected or replayed)"]
    K["Common clock"] -.-> R1
    K -.-> R2
    K -.-> V
    R1 <-->|over the air| B1["Base station 1"]
    R2 <-->|over the air| B2["Base station 2"]
    V --> F["Sensor fusion"]
    B1 --> F
    B2 --> F
    F --> C["Compare fused track<br/>with truth and best single sensor"]
    S --> C
```

For each base station, calculate delay, Doppler, angle, and echo strength from the same target position. Isolate the chambers or test zones so one simulator does not disturb the other node, unless that interference is part of the test.

**Adding a camera or LiDAR:** a radio simulator cannot create images or point clouds. There are three options:

| Option | How | Strength | Limit |
| :--- | :--- | :--- | :--- |
| **Inject data** | Feed synthetic or recorded data into the fusion software | Simple and repeatable | Skips the real camera/LiDAR hardware |
| **Show a scene** | Camera views a screen synchronized with the simulator | Includes the real camera | Does not work for LiDAR; screen effects |
| **Test outdoors** | All sensors observe a real target | Most realistic | Hard to repeat |

The automotive industry already does this: [Altran and NI](https://www.ni.com/en/solutions/transportation/adas-and-autonomous-driving-testing/adas-and-autonomous-driving-validation/altran-and-ni-demonstrate-adas-hil-with-sensor-fusion.html) synchronized a radar object simulator with a 3D camera scene to validate fusion. No equivalent published test for an ISAC base station was found in this search.

#### Step-by-Step Fusion Test

1. **Test each sensor alone.** Record its error, detection rate, and false alarms.
2. **Align time.** Give every sensor the same event and compare timestamps.
3. **Align position.** Place one still target at several known points. All sensors should report the same place.
4. **Fuse a single still target**, then a moving one.
5. **Compare with theory.** For independent, unbiased errors, the best possible fused error is `1 / √(1/σ₁² + 1/σ₂²)`. *Example:* errors of 3 m and 6 m give about 2.7 m. A much worse result suggests bias or wrong weights; a better one suggests a test mistake.
6. **Add several targets**, including close and crossing ones.
7. **Add faults one at a time** (table below), then combine them.
8. **Repeat with data traffic and realistic network delay.**

#### Two Different Timing Errors

These are often confused, but differ by about a million times:

| Error | Typical Scale | Effect | Example |
| :--- | :--- | :--- | :--- |
| **Radio timing** between nodes | Nanoseconds | Wrong distance | 3.3 ns of one-way error = 1 m |
| **Timestamp or report delay** | Milliseconds | Old position is fused with a new one | At 50 m/s, 20 ms = 1 m and 100 ms = 5 m |

#### What to Test at Each Fusion Level

| Level (see [Section 6.3](#63-where-fusion-happens)) | What Is Fused | Most Important OTA Check |
| :--- | :--- | :--- |
| **A / B:** signal or profile | Samples, delay/Doppler/angle profiles | Time and frequency alignment, plus phase alignment for coherent fusion; transport load |
| **C:** points | Range, speed, angle, confidence | Matching points to the right target; position and direction calibration |
| **D:** objects | Position, 3D velocity, confidence | Duplicate or conflicting objects; honest confidence values |

Start with **Level C**, which matches the recommended simulation in [Section 7.3](#73-multi-node-and-sensor-fusion-algorithms).

#### Fault Tests

| Fault | How to Create It | What Good Fusion Does |
| :--- | :--- | :--- |
| **Clock offset** | Add a known offset to one node | Accuracy falls gradually, not suddenly |
| **Late report** | Delay one sensor's messages | Uses the timestamp to correct, or ignores old data |
| **Position error** | Enter a slightly wrong location or direction for one node | Detects the constant offset or gives the node less weight |
| **Lost node** | Switch off one node during tracking | Keeps the track; error grows slowly |
| **False target** | Make one node report a target that does not exist | Rejects it |
| **Conflicting sensors** | Give radio and camera different target positions | Lowers confidence instead of averaging blindly |
| **Weak sensor** | Reduce echo strength, or darken the camera image | Moves weight to the better sensor |
| **Crossing targets** | Let two target paths cross | Keeps the correct identity for each target |

#### Fusion KPIs

| KPI | How to Measure | Example Limit |
| :--- | :--- | :--- |
| **Fusion gain** | `1 - RMSE_fused / RMSE_best_single_node` | Above 0 in normal conditions |
| **Fused detection and false alarm** | Same runs as the single sensors | ≥ 95% and ≤ 5% |
| **Coverage gain** | Extra area or time with a valid track | Compare with best single sensor |
| **Track quality** | GOSPA, track loss, ID switches | Compare designs |
| **Confidence honesty** | Share of true positions inside the reported 95% region | Near 95% |
| **End-to-end latency** | Target event to fused output, mean and 99th percentile | Set by the application |
| **Fault tolerance** | Error with one fault / error without | Compare designs |

Always compare with the **best** single sensor, using the same runs. Definitions are in [Section 7.5](#75-kpis-for-performance-and-efficiency).

#### Building an Outdoor Fusion Testbed

[2506.00624](https://arxiv.org/abs/2506.00624) describes a multi-node testbed with synchronized ground and flying nodes and centimeter-level positioning, built from commercial software-defined radios. [2507.12010](https://arxiv.org/abs/2507.12010) provides a public dataset from synchronized ground nodes and up to four drones. That dataset lets you try multi-node fusion **before** building your own setup.

### 8.10 Waveform and TDD/FDD Pattern Tests

The waveform and the uplink/downlink pattern decide **when and where the base station can "look"**. If they change, range, speed limits, and false targets change too, even when the hardware is the same. Test every pattern the product will use.

**Status, checked December 2026:** the draft 6G study [TR 38.760-1](https://www.3gpp.org/dynareport/38760-1.htm) uses CP-OFDM as the starting point and benchmark for sensing waveforms. It lists DDDSU (three downlink slots, one special, one uplink) with 30 kHz spacing among its 4 GHz evaluation assumptions.

#### Which Setting Affects What

| Setting | What It Controls | If Set Badly |
| :--- | :--- | :--- |
| **Bandwidth** | Range resolution | Close targets merge |
| **Total sensing time** | Speed resolution | Slow targets hide in clutter |
| **Spacing between sensing symbols** | Highest speed without ambiguity | Fast targets show the wrong speed |
| **Gaps in time** (TDD uplink) | False peaks in speed | Ghost targets |
| **Gaps in frequency** (comb pattern) | False peaks in range | Ghost targets |
| **Cyclic prefix length** | Longest echo delay without interference between symbols | Strong distant echoes raise the noise floor |

#### TDD: The Gap Problem

A TDD base station cannot use its own signal for sensing during uplink. These regular gaps create **ghost peaks** at regular speed steps.

**Example at 7 GHz, 30 kHz spacing, 20 ms sensing time** (simulated for this guide, no window, 6 downlink symbols in the special slot):

| Pattern | Repeats Every | Ghost Spacing | Strongest Ghost vs. Real Target |
| :--- | :--- | :--- | :--- |
| DDDSU, all downlink symbols used | 2.5 ms | 8.6 m/s | About 10 dB weaker |
| DDDDDDDSUU, all downlink symbols used | 5 ms | 4.3 m/s | About 9 dB weaker |
| Only **one** sensing symbol per DDDSU pattern | 2.5 ms | 8.6 m/s | **Equal**: real speed is unclear beyond ±4.3 m/s |

Strong *still* objects create ghosts at the same steps, so a building can look like a moving drone. [2406.12828](https://arxiv.org/abs/2406.12828) reports this TDD effect in a millimeter-wave ISAC proof of concept and compares ways to reduce it.

#### FDD: The Frequency Problem

An FDD base station transmits on one frequency and normally receives on another. To hear its own echo, it needs an **extra receiver on the downlink frequency** and strong isolation, because it transmits all the time. Without that receiver, use bistatic sensing. The advantage is that there are no uplink gaps, so sensing symbols can be spaced more evenly.

#### Test Cases

| Test | How | What to Check |
| :--- | :--- | :--- |
| **Reference** | Evenly spaced sensing symbols, no gaps | Best-case range, speed, and detection |
| **Each TDD pattern** | Same target, change only the pattern | Ghost level, speed error, detection |
| **Fast target** | Raise the simulated speed past the limit | Where the reported speed becomes wrong |
| **Target on a ghost** | Weak target at a ghost speed of a strong one | Whether the weak target is still found |
| **Strong still object** | Large echo at zero speed, no moving target | Ghosts reported as moving targets |
| **Pattern switch** | Change the pattern *during* tracking | Track loss, recovery time, wrong settings used |
| **Sparse signals** | Compare full signal, comb pattern, and reference signals only | Ghosts in range; accuracy per used resource |
| **Long range** | Target beyond the cyclic prefix distance (about 350 m at 30 kHz) | Gradual loss and higher noise floor |
| **Light and heavy traffic** | Change the amount of user data | Whether sensing needs data symbols to work |
| **FDD receiver** | Transmit at full power, receive on the downlink frequency | Isolation, noise floor, uplink impact |
| **Neighbor with a different pattern** | Second cell transmits while the first listens | Interference and false alarms |

**KPIs to add:** strongest ghost level (dB below the real target), ghost false alarm rate, largest correct speed, recovery time after a pattern switch, and sensing overhead.

#### How to Reduce Ghosts

1. **Use more downlink symbols**, not only one burst per pattern.
2. **Vary the spacing** of sensing symbols. This spreads ghosts out, but raises the background level.
3. **Combine signals** with different patterns. [2408.00679](https://arxiv.org/abs/2408.00679) combines positioning and demodulation reference signals to remove speed ambiguity (simulated).
4. **Use tracking history.** Real targets move consistently; ghosts often do not. [2611.06227](https://arxiv.org/abs/2611.06227) uses past estimates to remove range ghosts.
5. **Fuse several nodes.** Nodes with *different* patterns or carrier frequencies create ghosts at different speeds, so fusion can reject them. If all nodes use the same pattern and frequency, this helps less.

A window function lowers ordinary sidelobes, but does **not** remove ghosts caused by regular gaps.

### 8.11 AI Target Identification Tests

Detection answers "Is something there?" **Identification** answers "Is it a drone, a bird, or a car?" AI models often do this from **micro-Doppler**: small frequency changes caused by rotating blades or flapping wings.

#### Does the Base Station Need Continuous Training?

**No.** Changing the TDD pattern or waveform does not by itself require continuous training. It depends on the processing step:

| Processing Step | When the Pattern Changes |
| :--- | :--- |
| FFT, CFAR, angle estimation, classical fusion, tracking | **No training.** Load the new settings and recheck thresholds |
| AI model trained on **many** patterns | Usually no retraining, but **test it** on the new pattern |
| AI model trained on **one** pattern | Expect lower accuracy; adapt or retrain |

The pattern matters to AI because gaps add regular lines to the micro-Doppler image. At a 2.5 ms repeat, these lines are 400 Hz apart, and a model may confuse them with rotor blades.

#### Recommended Approach

```mermaid
flowchart LR
    T["Train on many<br/>patterns and sites"] --> V["Test on unseen<br/>patterns and sites"]
    V --> D["Deploy"]
    D --> M["Monitor"]
    M -->|"performance OK"| D
    M -->|"performance drops"| F["Fall back to<br/>safe mode"]
    F --> R["Collect checked data<br/>and retrain"]
    R --> V
```

1. **Train on variety:** several patterns, bandwidths, signal levels, distances, and angles.
2. **Tell the model the current pattern,** or convert all data to one common format first.
3. **Monitor** confidence, class mix, and agreement with other sensors.
4. **Fall back** to "unknown target" with normal tracking when the model is unsure.
5. **Retrain only when needed,** then repeat the full test before deployment.

**Avoid uncontrolled continuous training.** The model can learn from its own mistakes, forget rare targets, and change behavior after it was approved. 3GPP has studied model monitoring, switching, and fallback for the 5G air interface in [TR 38.843](https://www.3gpp.org/dynareport/38843.htm). Its use cases are channel feedback, beam management, and positioning, not target identification, but the same ideas apply.

#### When to Retrain

| Change | Retrain? |
| :--- | :--- |
| New TDD pattern **inside** the trained range | No; run a short check |
| New pattern, bandwidth, or band **outside** the trained range | Likely |
| New type of drone or other target | Likely; until then it should be reported as "unknown" |
| New site with different clutter | Check first; retrain if accuracy drops |
| New antenna or radio hardware | Check first; recalibrate before retraining |
| Slow drop in accuracy over months | Find the cause first; it may be hardware drift, not the model |

#### Test Cases

| Test | How | What It Shows |
| :--- | :--- | :--- |
| **Known conditions** | Same patterns and targets as in training | Best-case accuracy |
| **Unseen pattern** | Keep one TDD pattern out of training, then test on it | Whether the model depends on the pattern |
| **Unseen site** | Keep one site out of training | Whether it learned the target or the background |
| **Unknown target** | Present a target type not used in training | Whether it says "unknown" instead of guessing |
| **Weak signal** | Lower the echo strength step by step | Where identification fails; often before detection does |
| **Bird versus drone** | Similar size, speed, and distance | The most important confusion |
| **Pattern switch** | Change the pattern during tracking | Whether the label jumps |
| **Monitoring** | Create a known problem on purpose | Time until the system notices and falls back |
| **After retraining** | Repeat **all** old tests | Whether old targets were forgotten |

**Simulator warning:** a basic target simulator creates only distance, speed, and strength. For identification, it must also reproduce **micro-Doppler**, or you must use a real drone with spinning rotors.

**Data split:** never put parts of the same flight in both training and test data. The results will look much better than they really are.

#### KPIs

| KPI | How to Measure |
| :--- | :--- |
| **Accuracy per class** | Correct / all, for each class; do not report only the average |
| **Missed drones and false drone alarms** | Drone labeled as something else; bird labeled as drone |
| **Accuracy loss on unseen patterns** | Known-pattern accuracy minus unseen-pattern accuracy |
| **Unknown-target detection** | Share of new target types reported as "unknown" |
| **Confidence honesty** | Whether 90% confidence is correct about 90% of the time |
| **Decision time** | Time from first detection to a stable label |
| **Monitoring delay** | Time from a problem to an alarm or fallback |

**With sensor fusion:** repeat each test with radio only, camera only, and both. A camera helps to separate birds from drones in daylight, while radio still works at night. Check that a wrong label from one sensor does not overrule strong evidence from the other.

#### Published Examples

| Paper | What Was Done | Lesson |
| :--- | :--- | :--- |
| [2603.13112](https://arxiv.org/abs/2603.13112) (AirGuard) | Drone versus bird, micro-Doppler + range profile, simulated | Combining both features gave above 98% for each target type; each feature alone confused some targets |
| [2611.15612](https://arxiv.org/abs/2611.15612) | Unknown drone types with passive 5G radar | Classifiers can fail silently on new types; the wrong kind of synthetic data made this much worse |
| [2610.21225](https://arxiv.org/abs/2610.21225) | Rotor speed and direction from OFDM micro-Doppler, simulated and measured | Several base stations see the rotor from different angles, without needing phase synchronization |

No published test of target identification across *changing TDD patterns* was found in this search, so treat the unseen-pattern test as essential.

### 8.12 Sensor Fusion Security Tests

The fault tests in [Section 8.9](#89-sensor-fusion-ota-tests) assume that problems are **accidents**. Security tests assume that someone is **trying to fool the system**. An attacker can make false data look realistic, so passing the fault tests is not enough.

**Status, checked December 2026:** the 3GPP security study [TR 33.777](https://www.3gpp.org/dynareport/33777.htm) concludes:

| Topic | 3GPP Conclusion | What It Means for You |
| :--- | :--- | :--- |
| **Access to results, network links** | Reuse existing 5G protection, such as IPsec and DTLS | Check that it is switched on and works |
| **Fake or replayed radio signals** | No solution will be specified; possible checks are listed but not studied | Design and test your own defense |
| **Someone listening to the sensing signal** | Cannot be prevented; no solution will be specified | Know what an outsider could learn |

> **Safety and law:** run attack tests only on equipment you own or have written permission to test, in a shielded chamber, by cable, or on an isolated network. Jamming and false GNSS signals over the air are illegal in most countries, even for testing.

#### What to Protect and Test

| Area | Example Threat | Good Behavior | Where to Test |
| :--- | :--- | :--- | :--- |
| **1. Radio signal** | False echo, replayed signal, jamming | Reject it, or lower confidence and raise an alarm | Simulation, chamber |
| **2. Camera and LiDAR** | Bright light, misleading image, false points | Depend more on the other sensors | Recorded data, laboratory |
| **3. Time and position** | False GNSS signal, slowly shifted clock | Notice that nodes no longer agree; use a backup clock | Simulation, cable |
| **4. Network links** | Changed, repeated, or delayed reports | Reject them; ignore old timestamps | Isolated network |
| **5. Trusted node turned bad** | Base station or UE sends believable false data | Limit its influence; exclude it | Simulation, isolated network |
| **6. AI model** | Poisoned training data, disguised target | Report "unknown" or fall back | Offline |
| **7. Access and privacy** | Unauthorized request, too much data shared | Block it, record it, share only what is needed | Isolated network |

**Start with areas 1, 3, and 5.** They affect fusion directly, and you can simulate them without extra hardware.

#### Does Fusion Protect Against Attacks?

**Often, but not always.** This example has 5 nodes, each measuring a 2D position with 3 m error per axis (20,000 simulated trials per case, calculated for this guide):

| Case | Simple Average | Median | Outlier Check* |
| :--- | :--- | :--- | :--- |
| No attack | 1.9 m | 2.3 m | 2.0 m |
| One node wrong by 10 m | 2.8 m | 2.6 m | 2.6 m (bad node rejected 49% of the time) |
| One node wrong by 50 m | **10.2 m** | 2.6 m | 2.2 m (bad node always rejected) |
| **All** nodes wrong by 50 m (shared cause) | **50 m** | **50 m** | **50 m** (no more alarms than normal) |

<sub>Values are RMS position errors. *Each node is compared with the median of the others and removed if the difference is too large (99% limit). About 1% of good reports are also removed.</sub>

What this shows:

1. **Simple averaging is unsafe.** One bad node can move the result as far as it wants.
2. **Small, careful attacks are the hardest to find.** Test small and slowly growing errors, not only large ones.
3. **A shared weakness defeats fusion.** If every node uses the same GNSS time or the same map, they can all be wrong together and still agree.
4. **Two nodes are not enough.** They can show *that* something is wrong, but not *which one* is wrong. Use at least three independent sources.

#### Step-by-Step Security Test

1. **List what matters.** Which wrong result would cause the most harm: a missed drone, a false drone, or a wrong position?
2. **Define the attacker.** What can they reach: only the radio signal, one sensor, one node, or the network? How much do they know?
3. **Measure normal behavior** without an attack, including normal false alarms.
4. **Attack one input at a time,** from weak to strong.
5. **Add realistic attacks:** a false target that moves smoothly, or an error that grows slowly.
6. **Attack two inputs together** so that they agree with each other.
7. **Attack the shared parts:** clock, GNSS, map, and the fusion function itself.
8. **Check recovery.** Stop the attack and measure how long normal operation takes to return.
9. **Check the cost of the defense:** how many *real* targets are now rejected, and how much delay is added?
10. **Repeat after every software or AI model update.**

#### Test Cases

| Test | How (in simulation or a shielded setup) | What to Check |
| :--- | :--- | :--- |
| **False target** | Use the target simulator to create a target with no real object | Does another node or sensor contradict it? |
| **Realistic false target** | Same, with smooth movement and micro-Doppler | Do motion checks alone fail? |
| **Hidden target** | Raise the noise at one node | Does the system report "cannot see" instead of "empty"? |
| **Slow drift** | Move one node's reports by a small, growing error | Error reached before detection |
| **Shared clock error** | Shift the time of all nodes together | Does an independent clock or sensor notice? |
| **Repeated report** | Send an old, valid report again | Rejected by replay protection and timestamp check |
| **Changed report** | Alter a report on the way | Rejected by integrity protection |
| **Believable bad node** | One authenticated node sends false data | Encryption does not help here; does fusion limit it? |
| **Two bad nodes that agree** | Two of five nodes report the same false position | Does the defense still hold? |
| **Sensor blinded** | Remove or overexpose the camera image | Does the radio track continue? |
| **Unauthorized request** | Ask for results without permission | Blocked and logged |

**A "hidden target" matters most for drone detection.** The system must know the difference between "no target" and "I cannot see".

#### Defenses to Compare

| Defense | Helps Against | Limit |
| :--- | :--- | :--- |
| **Robust fusion** (median, outlier removal) | One bad node | Weak against small errors, many bad nodes, or shared errors |
| **Motion checks** | Sudden jumps | Realistic false targets pass |
| **Cross-sensor checks** | Attacks on one sensor type | Consistent attacks on several sensors |
| **Trust score per node** | Nodes that are often wrong | A node can behave well first, then attack |
| **Changing the sensing signal** | Attacks that need to predict the signal | Not studied by 3GPP; echoing the live signal may still work |
| **Encryption and integrity protection** | Changed or repeated messages | Does not stop false echoes or bad trusted nodes |
| **Independent time source** | False GNSS signals | Extra cost |

#### KPIs

| KPI | How to Measure |
| :--- | :--- |
| **Attack success rate** | Attacks that cause a wrong final result / all attacks |
| **Attack detection rate** | Attacks that raise an alarm / all attacks |
| **False attack alarms** | Alarms without an attack |
| **Time to detect** | Attack start to alarm |
| **Largest hidden error** | Biggest position error reached *without* an alarm |
| **Real targets rejected** | Correct targets removed by the defense |
| **Recovery time** | Attack end to normal accuracy |

Report **attack success** and **real targets rejected** together. A defense that rejects everything stops every attack, but is useless.

#### Published Examples

| Source | What It Shows | Lesson |
| :--- | :--- | :--- |
| [TR 33.777](https://www.3gpp.org/dynareport/33777.htm), clause 5.4 | An echo with changed time and Doppler can create a false target without decoding the signal | Encrypting the *data* does not protect *sensing* |
| [2611.08658](https://arxiv.org/abs/2611.08658) | Compares wall echoes with a digital twin to expose replayed drones (ray-tracing simulation) | Surroundings can help, but formal guarantees covered only 3 of 24 streets |
| [2304.14614](https://arxiv.org/abs/2304.14614) | Camera-only attacks compromised all six camera-LiDAR fusion models tested | AI fusion can be as weak as its weakest sensor |
| [2106.07098](https://arxiv.org/abs/2106.07098) | Simple LiDAR attacks failed against camera-LiDAR fusion, but attacks consistent with the camera worked | Test **consistent** attacks, not only simple ones |
| [2303.03470](https://arxiv.org/abs/2303.03470) | Monitoring sensor disagreement and fusing separate tracks greatly reduced attack success | Keep each sensor's result visible to the fusion step |

The last three come from vehicles, not base stations. No published security test of a base station fused with cameras or LiDAR was found in this search.

### 8.13 Outdoor and Field Tests

**Reference position:** put an RTK-GNSS receiver on the drone and log its time and position. As a rule of thumb, the reference should be about **10 times more accurate** than the limit you are testing. Align clocks and coordinate systems *before* the flight.

**Suggested flights:** hover, straight towards and away, sideways (little Doppler, so hard to separate from clutter), slow turns, two crossing drones, and flights near buildings. Also record periods with **no drone** to measure false alarms, and note birds and other traffic.

| Published Trial | Setup | Result | Lesson |
| :--- | :--- | :--- | :--- |
| [2605.23561](https://arxiv.org/abs/2605.23561) (Nokia Bell Labs) | Commercial 5G hardware at 27.6 GHz, small drone, GNSS reference | Detected up to 500 m; median range error 0.09 m near and 0.23 m far, **after removing fixed offsets** | Slow or turning drones were missed when clutter removal suppressed them |
| [2305.13924](https://arxiv.org/abs/2305.13924) | 5G base stations serving users | About 1 m accuracy; tracking beyond 1.4 km | Drone, car, and pedestrian tracked together |
| [2512.14608](https://arxiv.org/abs/2512.14608) | 16.3 GHz radar as an ISAC stand-in + RF sensors, RTK reference | Fused error similar to radar alone (about 22 m), but better coverage | Fusion can improve **coverage** even when accuracy stays the same |

### 8.14 Common Mistakes

| Mistake | Consequence | Prevention |
| :--- | :--- | :--- |
| Ignoring simulator delay | Every distance is wrong by the same amount | Calibrate with a known reflector |
| Testing only strong, single targets | Results look better than reality | Include weak, close, and slow targets |
| No target-free runs | False alarms stay hidden | Always include empty tests |
| Removing offsets after the test | Accuracy looks better than it is | Report results before *and* after correction |
| Tuning thresholds on the test data | Results do not repeat | Fix settings before the final test |
| Testing sensing without data traffic | Resource conflicts appear in the field | Test both together |
| Driving each sensor from a different scenario | Fusion looks bad, but the setup is wrong | Use one common target path and clock |
| Testing a UE only in its best direction, in free space | Real-world range is much shorter | Rotate the UE and add a hand phantom |
| Testing only one TDD pattern | Ghosts and speed limits appear after a network change | Test every pattern, and switch during tracking |
| Splitting one flight into training and test data | AI accuracy looks too high | Keep whole flights and sites separate |
| Testing only accidental faults, not deliberate attacks | Realistic false targets are accepted | Add the security tests in Section 8.12 |
| Comparing fusion with the average sensor | Fusion gain looks too high | Compare with the best single sensor |

### 8.15 Quick Checklist

- [ ] Pass limits and number of repetitions agreed before testing
- [ ] Chamber and simulator calibrated, with uncertainty recorded
- [ ] EIRP, beam pointing, and beam pattern checked with the sensing signal
- [ ] Empty-chamber false alarms measured
- [ ] Distance, speed, angle, sensitivity, and resolution tested
- [ ] Clutter, interference, and data traffic included
- [ ] Bistatic pairs tested with a shared clock *and* with normal synchronization
- [ ] UE sensing tested in many directions, with a hand phantom, and while moving (if UEs are used)
- [ ] Every TDD/FDD pattern tested, including ghost level and a pattern switch during tracking
- [ ] AI identification tested on unseen patterns, unseen sites, and unknown targets (if AI is used)
- [ ] AI monitoring, fallback, and retraining rules agreed and tested (if AI is used)
- [ ] All sensors driven by one common scenario and clock
- [ ] Fusion compared with the best single sensor
- [ ] Fusion checked with time errors, position errors, late reports, and a lost node
- [ ] Security tested against false targets, slow drift, a bad trusted node, and a shared clock error
- [ ] Attack tests done only with permission, in a shielded or isolated setup
- [ ] Outdoor results compared with an independent reference
- [ ] Same scenarios run in simulation, chamber, and field, and differences explained

**Tip:** reuse the scenarios from [Section 7.6](#76-suggested-simulation-plan). If simulation and chamber results disagree, check calibration first, then hardware effects such as phase noise and self-interference.

<sub>Get radio transmission and drone flight permissions before outdoor tests. Delay, Doppler, path loss, and repetition numbers are calculated for this guide.</sub>

---

## 9. Practical Sensor Fusion Design

Sections 7 and 8 explain which algorithms to use and how to test them. This section covers four design questions that often decide whether fusion **works at all**:

| Question | If Ignored | Section |
| :--- | :--- | :--- |
| Do all sensors agree on *where* and *when*? | Fusion makes the result worse | [9.1](#91-aligning-the-sensors) |
| Which detections belong to the *same* target? | Wrong, merged, or false targets | [9.2](#92-matching-and-tracking-targets) |
| Is some information *late* or counted *twice*? | The system is too confident | [9.3](#93-late-reports-and-shared-errors) |
| Are the nodes in *good positions*? | Accuracy is limited, whatever the algorithm | [9.4](#94-placing-the-nodes) |

**Solve them in this order.** Better matching cannot repair poor alignment, and a better algorithm cannot repair poor geometry.

<sub>Numbers in this section are calculated or simulated for this guide with simple, ideal models. Use them to understand the effects, not to predict a real system. Links to papers are given where a source is used; the rest is engineering guidance.</sub>

### 9.1 Aligning the Sensors

Every sensor reports positions in its own coordinates and with its own clock. Before fusion, convert everything to **one map** and **one time**.

#### Position and Direction

| Sensor | What It Measures | What You Need to Convert It |
| :--- | :--- | :--- |
| **Base station** | Range, angle, speed | Position, height, and direction of the antenna |
| **LiDAR** | 3D points | Position and direction of the unit |
| **Camera** | Pixels, **no direct distance** | Position, direction, lens parameters, and a distance from another source |

**Direction errors matter most at long range:**

| Direction Error | At 50 m | At 100 m | At 300 m | At 500 m |
| :--- | :--- | :--- | :--- | :--- |
| 1° | 0.9 m | 1.7 m | 5.2 m | 8.7 m |
| 0.2° | 0.2 m | 0.3 m | 1.0 m | 1.7 m |

**How to align two sensors**

1. **Start with a survey:** measure position and direction with accurate GNSS and an angle reference.
2. **Collect shared targets:** let both sensors observe the same drone or vehicle, spread over the *whole* area.
3. **Calculate the correction:** find the shift and rotation that best match both sets of positions (least squares).
4. **Check with new data** that was not used in step 3.
5. **Repeat regularly.** Wind, temperature, and maintenance can move a mast or camera.

**How many shared points?** For points spread over 100 m × 100 m with 1 m error per axis, the remaining direction error was about 1.2° with 3 points, 0.5° with 10, and **0.2° with 50**. More points and a wider spread both help.

[2211.01871](https://arxiv.org/abs/2211.01871) aligns radar and camera in position *and* time without special calibration targets. It relies on the sensors moving, so it suits vehicles and drones; fixed base stations need moving *targets* instead.

#### Time

1. Give every measurement a timestamp for **when it was measured**, not when it was sent or received.
2. Use one common clock for all sensors.
3. Move all measurements to the same moment before fusion: `new position = old position + speed × time difference`.

*Example:* a drone at 50 m/s moves 5 m in 100 ms. After this correction, an unexpected acceleration of 5 m/s² leaves only about 2.5 cm of error.

**Warning sign:** if the difference between two sensors *always points the same way*, the cause is probably alignment, not noise. Fix it before tuning the fusion algorithm.

### 9.2 Matching and Tracking Targets

Matching (also called **data association**) decides which detections come from the same target. It is easy with one target and difficult with several close ones.

#### Step 1: Remove Impossible Matches (Gating)

Compare only detections that are close enough, given their errors. For a 2D position, a common limit is a normalized squared distance of **9.21**, which keeps 99% of correct matches. For 3D, use 11.34. If the gate is too small, real matches are lost; if it is too large, wrong matches enter.

Speed also helps: two nearby drones flying in opposite directions are easy to separate. Compare full velocities or predicted values, because each node sees only the speed along its *own* viewing direction.

#### Step 2: Choose a Matching Method

| Method | How It Works | Use When | Weakness |
| :--- | :--- | :--- | :--- |
| **Nearest neighbor** | Each detection takes the closest one | Few, well-separated targets | Can use one detection twice |
| **Global matching** (Hungarian) | Finds the best overall set of pairs | **Default starting point** | One fixed decision, even when unsure |
| **JPDA** | Weights several possible matches | Clutter and close targets | Close tracks can merge |
| **MHT** | Keeps several explanations and decides later | Difficult cases with enough computing power | Complex; close tracks can push apart |
| **PMBM / belief propagation** | Models matches and target existence together | Many targets, unknown number | Harder to implement |

[2308.06326](https://arxiv.org/abs/2308.06326) explains the merging and pushing effects of JPDA and MHT.

**How much does the method matter?** Two targets, two sensors, 3 m error per axis:

| Distance Between Targets | Wrong Matches: Nearest Neighbor | Wrong Matches: Global |
| :--- | :--- | :--- |
| 5 m | 59% | 25% |
| 10 m | 22% | 3% |
| 15 m | 5% | 0.1% |
| 20 m | 0.8% | Close to 0% |

Global matching is clearly better, but when targets are closer than about three times the sensor error (10 m here), **no method that uses position alone is fully reliable**. Add speed, tracking history, or camera appearance.

#### Step 3: Manage the Tracks

| Decision | Common Starting Rule | Trade-Off |
| :--- | :--- | :--- |
| **Start a track** | Confirm after 3 detections in 5 updates | Stricter = fewer false tracks, but slower |
| **Continue without detection** | Predict, and increase the uncertainty | Too long = track follows the wrong object |
| **Delete a track** | After several missed updates | Too early = the target gets a new identity |
| **Hand over to another node** | Send position, speed, uncertainty, identity, and time | Too late = track is lost at the border |

[2411.01871](https://arxiv.org/abs/2411.01871) studies how base stations hand over tracked targets to neighbors (simulated).

#### Ghosts From Wrong Matching

If nodes measure only **range**, wrong combinations can create targets that do not exist. [2108.09177](https://arxiv.org/abs/2108.09177) describes this effect for base stations and solves matching and position together. Angle, speed, or an extra node also helps to remove ghosts. [2611.06236](https://arxiv.org/abs/2611.06236) uses several receivers to remove a different type, caused by gaps in the sensing signal (see [Section 8.10](#810-waveform-and-tddfdd-pattern-tests)).

### 9.3 Late Reports and Shared Errors

#### Late Reports

Sensors and networks have different delays, so reports can arrive late or in the wrong order.

| Option | How It Works | Best For | Cost |
| :--- | :--- | :--- | :--- |
| **Wait (buffer)** | Hold data briefly, then process it in the right order | Small, predictable delays | Adds delay to every result |
| **Go back and recalculate** | Return to the earlier state, add the late report, and move forward again | Accuracy matters most | Memory and computing |
| **Discard** | Ignore reports older than a limit | Very late or unimportant data | Loses information |

**Suggested start:** buffer for a time that covers most reports, for example 95% of them, and discard the rest. Record how many are discarded. Never process a late report as if it were new.

#### Counting the Same Information Twice

Standard fusion assumes that sensor errors are **independent**. They are often not, for example when:

- Two nodes use the same wrong map, clock, or weather model.
- Node A sends its track to B, and B later sends back a result that already contains A's data.
- Two trackers assume the same target motion.

The result looks *more certain than it is*. Two sensors with 3 m error per axis, fused by simple averaging:

| Relation Between Errors | Real Error (RMS) | Error the System Claims | True Position Inside the Claimed 95% Region |
| :--- | :--- | :--- | :--- |
| Independent | 3.0 m | 3.0 m | 95% (correct) |
| Half shared (correlation 0.5) | 3.6 m | 3.0 m | 87% |
| Mostly shared (correlation 0.9) | 4.1 m | 3.0 m | **79%** |

The position itself is not much worse. The danger is the **false confidence**, because later steps such as gating and tracking depend on it.

**What to do**

1. **Prefer original measurements** over already fused tracks. Level C points are safer to combine than tracks.
2. **Record the origin** of each report, so the same data is never used twice.
3. **Do not send fused results back** as if they were new measurements.
4. **Use covariance intersection** when the relation is unknown. It does not claim extra certainty: in the example above, the true position was inside its 95% region 96-99.8% of the time. The cost is that it is too careful when errors really are independent.
5. **Remember its limit:** covariance intersection does *not* correct a constant error shared by all sensors. Only an independent reference can reveal that.

[2203.16964](https://arxiv.org/abs/2203.16964) tests fusion that considers shared errors, using vehicles and a roadside unit. [2607.07114](https://arxiv.org/abs/2607.07114) shows that position errors and lost messages can create ghost vehicles, so more data does not always improve the result.

### 9.4 Placing the Nodes

A base station usually measures **distance much better than sideways position**. At 500 m, range may be accurate to 1 m, while a 1° angle error means 8.7 m sideways. A second node looking **from a different side** corrects this, because its accurate direction covers the weak direction of the first.

**Example:** two nodes, each 500 m from the target, with 1 m range error and 1° angle error:

| Angle Between the Two Views (Seen From the Target) | Fused Position Error (RMS) |
| :--- | :--- |
| One node only | 8.8 m |
| 0° (same side) | 6.2 m |
| 10° | 5.0 m |
| 30° | 2.6 m |
| 60° | 1.6 m |
| **90°** | **1.4 m** |
| 180° (opposite sides) | 6.2 m |

The second node gives a small gain on the same side, but a **six times** lower error at 90°. Opposite sides are as weak as the same side, although they can help when a building blocks one view.

**Placement rules**

1. **Aim for 60-120° between views** in the most important areas.
2. **Plan for a lost node.** Three well-spread nodes keep a good angle if one fails, and allow a majority check (see [Section 8.12](#812-sensor-fusion-security-tests)).
3. **Vary the height** if vertical position matters. Nodes at the same height give weak vertical information about distant targets at a similar height.
4. **Check line of sight** for every important area, not only the distance.
5. **Give each sensor its role:** radio for long range and night, cameras for identification, LiDAR for precise short-range shape.
6. **Report results as a map,** not one average number. An average hides weak areas.

Communication networks are placed for *coverage*, usually with one strong node per area. Sensing fusion needs *several* views of the same area, so a good communication layout may be a poor sensing layout. [2506.18009](https://arxiv.org/abs/2506.18009) studies this trade-off. It also finds that cooperating base stations extend coverage, but accuracy gains become small as the sensing area covers more dimensions.

### 9.5 Design Checklist

- [ ] All sensors use one map and one clock, checked with a shared target
- [ ] Remaining direction error is small enough at the *longest* distance
- [ ] Every measurement carries its measurement time, uncertainty, and origin
- [ ] Global matching used as the baseline, and tested with close targets
- [ ] Rules for starting, deleting, and handing over tracks are defined
- [ ] Limit for late reports is set, and discarded reports are counted
- [ ] No information is counted twice; claimed uncertainty is compared with real error
- [ ] Important areas are seen from two directions, ideally 60-120° apart
- [ ] Performance is checked with one node missing

**Using this in your simulation:** in [Section 7.6](#76-suggested-simulation-plan), add node placement (9.4) and matching (9.2) at step 5, alignment errors and late reports (9.1 and 9.3) at step 6, and track rules (9.2) at step 7.

---

## 10. Sensing and Communication Together

A base station has one job already: serving users. Sensing shares the same **time, frequency, power, antennas, and energy**. This section explains what sensing costs, how to protect users, and how sensor fusion can lower the cost.

| Question | Section |
| :--- | :--- |
| Does sensing disturb the control channel? | [10.1](#101-protecting-control-channels) |
| How do sensing and user data share the data channel? | [10.2](#102-sharing-the-data-channel) |
| Does sensing change the measured channel quality? | [10.3](#103-channel-quality-and-interference) |
| How much capacity does sensing cost? | [10.4](#104-capacity-cost) |
| How can energy be saved? | [10.5](#105-saving-energy) |
| What should happen with an unidentified target? | [10.6](#106-handling-unidentified-targets) |

<sub>Example numbers are calculated for this guide with simple models and the parameters of Section 7.6. Advice without a link is engineering guidance, not a 3GPP requirement.</sub>

### 10.1 Protecting Control Channels

Control signals keep users connected. If sensing overwrites them, users can lose data or drop out completely, so **control signals come first**.

| Signal | What It Does | If Sensing Overwrites It | Rule |
| :--- | :--- | :--- | :--- |
| **SSB** (synchronization block) | Lets devices find the cell | Devices cannot connect or measure the cell | Never overwrite |
| **PDCCH** (downlink control) | Tells devices when and where their data is | The device misses its data completely | Never overwrite; usually the first 1-3 symbols of a slot |
| **DMRS** (reference signal inside data) | Lets devices decode data | The whole data block may fail | Never overwrite; may be *reused* for sensing |
| **CSI-RS** (measurement signal) | Lets devices measure quality | Wrong quality reports | Avoid, or reuse for sensing |
| **PUCCH / PRACH** (uplink control and access) | Confirms data and starts connections | Lost confirmations, failed access | Protect from sensing interference of *neighbor* cells |

**Where can sensing go?** With 30 kHz spacing and one sensing symbol every 7 symbols, start at **symbol 3** of the slot. Sensing then uses symbols 3 and 10, and stays clear of a control region of up to 3 symbols. Two more checks are needed:

- **SSB:** with 30 kHz spacing, SSBs can occupy symbols 2-5 and 8-11 in some slots. Leave out those 20 resource blocks, or skip sensing in those slots.
- **DMRS:** compare the sensing symbols with your DMRS configuration and move one of them if they overlap.

**Can control signals be used for sensing?** Yes, their echoes cost nothing extra. But they are narrow or irregular, so range resolution is poor and results depend on traffic. Use them as a bonus, not as the main sensing signal.

### 10.2 Sharing the Data Channel

| Method | How It Works | Advantage | Disadvantage |
| :--- | :--- | :--- | :--- |
| **Separate time** | Some symbols are only for sensing | Simple, clean sensing | Direct loss of capacity |
| **Separate frequency** | Some resource blocks are only for sensing | Data continues | Less bandwidth = poorer range resolution |
| **Separate beams** | One beam for users, one for sensing | Same time and frequency | Power is split; beams disturb each other |
| **Overlap in power** | Sensing signal placed on top of data | No separate resources | Interference must be removed |
| **Use the data itself** | The base station knows what it sent, so it uses the data echo | Almost no extra cost | Only works where and when users have traffic |

The draft 6G study [TR 38.760-1](https://www.3gpp.org/dynareport/38760-1.htm) lists time, frequency, code, space, and power sharing as options to study. Papers show the choices: [2511.22703](https://arxiv.org/abs/2511.22703) reviews sensing with data, [2409.20420](https://arxiv.org/abs/2409.20420) overlaps data and a sensing signal (simulated), and [2505.12555](https://arxiv.org/abs/2505.12555) uses the uplink data channel for bistatic sensing (simulated).

**Suggested start:** use the data echo where traffic exists, and add dedicated sensing symbols only where it does not.

**Tell the device about the gap.** If sensing replaces data symbols without the device knowing (*puncturing*), the device tries to decode the sensing signal as data, and errors rise. If the device knows (*rate matching*), it skips those symbols, and only a little capacity is lost.

**Keep the sensing signal steady.** Doppler processing needs a stable phase during the whole look (64 ms at 7 GHz in Section 7.6). TR 38.760-1 lists events that may break it, including uplink/downlink switching, beam switching, power changes, and frequency allocation changes. Normal data scheduling causes several of these, so include them in your simulation.

### 10.3 Channel Quality and Interference

Devices report channel quality (CQI), and the base station uses it to choose the data rate. Sensing can make these reports wrong:

| Situation | What Happens | Result |
| :--- | :--- | :--- |
| Quality measured *without* sensing, data sent *with* sensing | Report is too good | Data rate too high, more errors and retransmissions |
| Quality measured *with* sensing, data sent *without* | Report is too poor | Data rate too low, wasted capacity |
| Sensing beam sweeps past a user | Interference appears briefly | Quality jumps up and down |
| Neighbor cell senses while this cell receives uplink | Strong interference | Weak users suffer first |

**How much does interference matter?** For a user with 20 dB signal quality:

| Sensing Interference Compared With Noise | Quality Loss | Capacity Loss |
| :--- | :--- | :--- |
| 10 dB below noise | 0.4 dB | 2% |
| 6 dB below noise | 1.0 dB | 5% |
| Equal to noise | 3.0 dB | 15% |
| 6 dB above noise | 7.0 dB | 34% |

**Practical target:** keep sensing interference at least **6 dB below noise** at the users.

**What to do**

1. Measure quality separately for symbols with and without sensing.
2. Point low-signal directions (nulls) of the sensing beam towards active users.
3. Coordinate sensing times between neighbor cells.
4. Avoid symbols used by low-delay or emergency traffic.

**Sensing can also improve quality.** Knowing where a user or blocker is allows faster beam selection (see [Section 7.4](#74-sensing-assisted-beam-management)). Count this benefit too.

### 10.4 Capacity Cost

3GPP counts sensing resources in three types (TR 38.765, clause 6.2):

- **Type 1:** used for sensing
- **Type 2:** the part of Type 1 that *also* carries communication
- **Type 3:** not used for sensing, but blocked for communication because of it

```
Total sensing share = (Type 1 + Type 3) / all resources
Real cost to users  = (Type 1 - Type 2 + Type 3) / all resources
```

Report **both**. Sensing that reuses data can have a large share but almost no cost.

**Example** with the Section 7.6 settings (7 dedicated sensing symbols in each 70-symbol DDDSU pattern, full bandwidth):

| Sensing Activity | Share of All Resources |
| :--- | :--- |
| Continuous | 10% |
| Scan 16 directions once every 10 s (64 ms each) | 1.0% |
| Follow one target, one look per second | 0.6% |

One full scan of 16 directions takes about **1 second**. To scan faster, use several receive beams at once, shorter looks, or fewer directions. Each choice reduces sensitivity or resolution, or needs more hardware.

**Include the fusion traffic.** Reports to the Sensing Function also use network capacity: from a few Kb for objects to hundreds of Gb for raw profiles (see [Section 6.3](#63-where-fusion-happens)).

**Adapt to traffic.** [2606.21677](https://arxiv.org/abs/2606.21677) found that adapting sensing to network load kept more throughput than a fixed reservation (simulated). When the network was very busy, extra passive sensors reduced lost tracks, which is a direct benefit of fusion.

### 10.5 Saving Energy

A base station saves energy by switching parts off when there is no traffic. Continuous sensing prevents that sleep. The main idea is therefore: **sense only when it adds information**.

| Idea | How It Works | Risk |
| :--- | :--- | :--- |
| **Trigger by another sensor** | A camera or passive receiver watches; full sensing starts when something appears | The first sensor misses the target |
| **Skip when confident** | Do not sense while the track is predictable | Sudden turns are noticed late |
| **Share the work** | Only the best-placed nodes sense; others sleep | Fewer views, weaker protection against failures |
| **Combine with data** | Sense when the transmitter is already on | Depends on traffic |
| **Short and strong** | Send the energy in a short burst, then sleep | Shorter looks give poorer speed resolution |
| **Use fewer antennas for searching** | Full array only for precise tracking | Shorter range while searching |
| **Process less** | Send points instead of raw data; run AI only on detections | Some information is lost |

[2607.13470](https://arxiv.org/abs/2607.13470) skips sensing when a Kalman filter is confident, and keeps a minimum level for safety. [2306.15303](https://arxiv.org/abs/2306.15303) shows that, for sensing alone, sending the energy in the shortest possible time saves the most. Both are simulations or theory.

**Always calculate the net result:**

```
Net saving = energy saved by sensing less
           - energy of cameras, LiDAR, and extra nodes
           - energy for sending and fusing the data
```

A LiDAR or an AI server that runs all day can use more energy than the sensing it replaces.

**Never save energy blindly.** Set a minimum scan rate for safety-critical areas. When a sensor sleeps, the system must report "not monitored", not "empty".

### 10.6 Handling Unidentified Targets

An unidentified target is **detected, but its type or owner is unknown**. Radio sensing can often tell *what* it is (drone or bird), but usually not *whose* it is or whether it has permission. Keep these questions separate:

| Question | Who Can Answer |
| :--- | :--- |
| Is something there? | Radio sensing, radar |
| What is it? | Micro-Doppler, camera, LiDAR (see [Section 8.11](#811-ai-target-identification-tests)) |
| Who owns it, and is it allowed? | Drone identification broadcast, flight plans, network registration |
| Is it dangerous? | The responsible authority, **not** the sensing system |

**Recommended process: collect more evidence step by step**

```mermaid
flowchart TB
    D["Detected"] --> T["Track it<br/>label: unknown"]
    T --> Q{"Identified with<br/>high confidence?"}
    Q -->|yes| L["Assign type,<br/>keep checking"]
    Q -->|no| M["Longer look and<br/>better viewing angle"]
    M --> S["Ask another node<br/>or camera"]
    S --> R["Compare with flight plans<br/>and identification signals"]
    R --> C{"Identified now?"}
    C -->|yes| L
    C -->|no| A["Report as unknown with<br/>confidence; person decides"]
```

**Rules**

1. **Never force a label.** "Unknown" is a correct and useful answer.
2. **Never delete an unknown target.** Track it like any other.
3. **Set a time limit** for each step, so that a fast target does not pass while evidence is collected.
4. **Give unknown targets priority** for sensing resources, based on position, direction, and speed.
5. **Limit the number of targets with extra sensing.** Otherwise a group of birds, or an attacker with many false targets, can use up the capacity (see [Section 8.12](#812-sensor-fusion-security-tests)).
6. **Keep the evidence** and use checked cases for later training.
7. **Protect privacy.** People can also appear as unknown targets. Store only what is needed.

### 10.7 How Sensor Fusion Helps, and What It Costs

| Topic | Fusion Can Help By | But It Also Adds |
| :--- | :--- | :--- |
| **Control and data channels** | Needing fewer sensing symbols per node | Coordination between nodes |
| **Channel quality** | Predicting blockage and choosing better beams | Dependence on correct sensor data |
| **Capacity** | Sensing only where needed | Reporting traffic |
| **Energy** | Letting most nodes sleep | Energy for cameras and computing |
| **Unidentified targets** | Combining different types of evidence | Conflicts that must be resolved |

**Fair comparison:** test the same scenario with (1) communication only, (2) continuous sensing, (3) adaptive sensing with one sensor, and (4) adaptive sensing with fusion.

### 10.8 KPIs and Checklist

| KPI | How to Measure |
| :--- | :--- |
| **Control channel error rate** | PDCCH errors with and without sensing |
| **User throughput** | Average *and* the weakest 5% of users |
| **Retransmission rate** | With and without sensing |
| **Channel quality error** | Reported quality minus real quality during data |
| **Sensing share and real cost** | Both 3GPP formulas in 10.4 |
| **Energy per hour** | Whole system, including sensors and computing |
| **Sleep time lost** | Reduction in base station sleep caused by sensing |
| **Time to identify** | First detection to a confident label |
| **Unidentified rate** | Targets still unknown when they leave the area |

- [ ] Sensing never overwrites SSB, PDCCH, or DMRS
- [ ] Devices know which symbols are skipped
- [ ] Channel quality is measured with and without sensing
- [ ] Total share and real cost are both reported
- [ ] Weakest users are checked, not only the average
- [ ] Net energy includes cameras, computing, and data transport
- [ ] Minimum scan rate is defined, and "not monitored" differs from "empty"
- [ ] A process with time limits exists for unidentified targets
- [ ] Fusion is compared with communication only *and* with one sensor

---

## 11. The Sensor Fusion Server

The fusion server receives data from many sensors and turns it into **one result**. This section explains where it sits, what it exchanges with other parts, how to size it, and how to test it.

**Status, checked December 2026:** "fusion server" is not a 3GPP term. The closest 3GPP function is the **Sensing Function (SenF)** in [TS 23.137](https://www.3gpp.org/dynareport/23137.htm). Some details there are still open, and 3GPP leaves the fusion method itself to the implementation.

### 11.1 Where It Sits

There are really **two** fusion roles:

| Role | Combines | Location in Release 20 | Defined by 3GPP? |
| :--- | :--- | :--- | :--- |
| **Radio fusion** | Several base stations | Sensing Function (SenF), a core network function | Yes: role and interfaces, but not the algorithm |
| **Multi-sensor fusion** | SenF results + camera, LiDAR, and other data | Application server (AF) | No: Release 20 sensing covers 3GPP radio signals only |

```mermaid
flowchart LR
    subgraph RAN["Radio network"]
        G1["gNB 1"]
        G2["gNB 2"]
    end
    subgraph CORE["Core network"]
        S["Sensing Function (SenF)<br/>RADIO FUSION"]
        N["NEF"]
        R["NRF"]
    end
    subgraph APP["Application side"]
        A["Application server (AF)<br/>MULTI-SENSOR FUSION"]
        U["User display or<br/>drone control"]
    end
    C["Cameras / LiDAR"]
    G1 <-->|"SEN2 (Ns)"| S
    G2 <-->|"SEN2 (Ns)"| S
    S <-->|SEN1| N
    N <-->|N33| A
    S -.->|"SEN3 (trusted AF only)"| A
    S -.->|registers| R
    C -->|"not standardized"| A
    A --> U
```

#### Where to Install It

3GPP defines the *function*, not the building or machine. The choice is a design decision:

| Place | Advantage | Disadvantage | Best For |
| :--- | :--- | :--- | :--- |
| **At the base station** | Shortest delay, raw data stays local | Sees only its own area; limited computing | First processing, fusion within one site |
| **Edge site** (near several base stations) | Short delay, sees a whole area | More sites to operate | **Recommended start:** drone tracking, camera fusion |
| **Central data center** | Large computing power, wide view | Longer delay, more transport | Wide-area monitoring, AI training |

**Is distance a problem?** Light in fiber needs about 1 ms for a 100 km round trip, and 5 ms for 500 km. Routers, waiting lines, and processing usually add more than the fiber. The bigger reason for the edge is often **data volume**, not distance.

**Suggested split:** each base station detects points (Level C), the edge server combines them, and the central site handles long-term storage and AI training.

### 11.2 How It Interacts With Other Parts

| Part | Sends to SenF | Receives From SenF | Interface |
| :--- | :--- | :--- | :--- |
| **Base station (gNB)** | Supported area, sensing data, failure messages | Area, duration, reporting type, measurement ID | SEN2, using Ns (TS 38.480 / 38.482 / 38.483) |
| **NEF** | Requests from external applications | Results and status | SEN1 |
| **Trusted application** | Requests | Results and status | SEN3 |
| **External application** | Requests, through the NEF | Results, through the NEF | N33 |
| **NRF** | - | Registration with service area, so that others can find the SenF | Nnrf |
| **Management system (OAM)** | Configuration and permissions | Alarms and statistics (vendor-specific) | Operator-specific |

#### Normal Message Flow

```mermaid
sequenceDiagram
    participant A as Application (AF)
    participant N as NEF
    participant S as SenF
    participant G as Base stations
    Note over G,S: Before: Ns Setup, base stations report supported areas
    A->>N: 1. Request (area, time, accuracy)
    N->>N: 2. Check permission, find SenF
    N->>S: 3. Forward request
    S->>S: 4. Check permission, select base stations
    S-->>A: 5. Accepted (through NEF)
    S->>G: 6. Sensing Request (measurement ID, area)
    G-->>S: 7. Sensing Response
    loop Until stopped
        G->>S: 8. Sensing Report
        S->>S: 9. Align, match, fuse, track
        S-->>A: 10. Result (through NEF)
    end
```

<sub>Simplified from TS 23.137, clause 6.2.1, and TR 38.765, clause 8. A trusted application contacts the SenF directly. The multi-sensor fusion with cameras happens in the application after step 10.</sub>

#### Details That Affect Your Design

1. **One request, one SenF.** Changing to another SenF during a request is **not supported** in Release 20. The server must therefore be reliable *by itself*, for example with a standby copy.
2. **Three report types:** once, periodic, or on an event (for example, an object enters an area).
3. **"No object" is a valid result.** It must be clearly different from "sensing failed" or "area not covered".
4. **Results include an object ID.** Keeping the same ID for the same object depends on your tracking quality.
5. **The SenF can react.** If results are not good enough, it may choose other base stations or change the settings.
6. **A base station can stop sensing** and send a failure message. The server must continue with the others.

### 11.3 Inside the Server

```mermaid
flowchart LR
    I["Step 1<br/>Receive<br/>and check"] --> B["Step 2<br/>Buffer<br/>by time"]
    B --> L["Step 3<br/>Align<br/>position"]
    L --> M["Step 4<br/>Match"]
    M --> F["Step 5<br/>Fuse"]
    F --> T["Step 6<br/>Track"]
    T --> O["Step 7<br/>Check quality<br/>and send"]
    T -.->|"change settings"| X["Sensing control"]
    I -.-> H["Health monitor<br/>and logs"]
    O -.-> H
```

| Step | Main Task | See |
| :--- | :--- | :--- |
| 1. Receive and check | Reject damaged, repeated, or impossible reports | [Section 8.12](#812-sensor-fusion-security-tests) |
| 2. Buffer | Put reports in time order | [Section 9.3](#93-late-reports-and-shared-errors) |
| 3. Align | Convert to one map | [Section 9.1](#91-aligning-the-sensors) |
| 4-6. Match, fuse, track | Create stable targets | [Section 9.2](#92-matching-and-tracking-targets) |
| 7. Check and send | Add confidence, compare with the requested quality | [Section 7.5](#75-kpis-for-performance-and-efficiency) |

**Keep control and processing separate.** 3GPP names these parts SenF-C and SenF-P, with no standard interface between them. If the processing part is overloaded, the control part can still answer requests and reduce the load.

### 11.4 Sizing the Server

#### Incoming Data

| Example | Calculation | Load |
| :--- | :--- | :--- |
| **Level C**, 100 base stations, 1 report per second | 100 × 20 kb × 1 | 2 Mbit/s |
| **Level C**, 100 base stations, 10 reports per second | 100 × 20 kb × 10 | 20 Mbit/s |
| **Level B**, 10 transmission points, 50 Mb each, once per second | 10 × 50 Mb × 1 | 500 Mbit/s |
| **Level B**, 10 transmission points, 10 Gb each, once per second | 10 × 10 Gb × 1 | 100 Gbit/s |

<sub>The payload sizes are examples within the ranges of TR 38.765 (see [Section 6.3](#63-where-fusion-happens)). Protocol overhead is not included.</sub>

For Level C, the network is rarely the limit. For Level B, it usually is.

#### Processing Time

**Never plan for 100% load.** When reports arrive randomly, waiting time grows quickly:

| Server Load | Average Time | Slowest 1% |
| :--- | :--- | :--- |
| 50% | 2 × processing time | 9 × |
| 70% | 3.3 × | 15 × |
| 80% | 5 × | 23 × |
| 90% | 10 × | 46 × |
| 95% | 20 × | 92 × |

<sub>Simple queue model (M/M/1). Real servers differ, but the shape is typical.</sub>

*Example:* if one report needs 2 ms, 1% of the reports take longer than about 46 ms at 80% load, and 92 ms at 90%. **Plan for at most 60-70%** in the busiest hour.

Two more effects need attention:

- **Bursts:** base stations often report at the same moment. Spread the report times if possible.
- **Number of targets:** the work of global matching can grow with the *third power*, so twice the targets may need up to eight times the work. Divide the area into smaller regions, and remove impossible matches first.

#### Delay Budget

Set one total limit, then divide it. Example for a drone tracking application with a 500 ms target:

| Part | Example Budget |
| :--- | :--- |
| Sensing look (7 GHz, Section 7.6) | 64 ms |
| Base station processing | 50 ms |
| Transport to the server | 10 ms |
| Waiting for late reports (buffer) | 100 ms |
| Matching, fusion, tracking | 50 ms |
| Result to the application | 26 ms |
| **Reserve** | 200 ms |

At 50 m/s, a drone moves **25 m in 500 ms**. Always send the measurement time with the result, so that the application can correct for this.

### 11.5 Testing the Server

Most server tests need **no radio and no chamber**. You can replace base stations with software that sends prepared data, and start testing early.

```mermaid
flowchart LR
    D["Scenario with<br/>known truth"] --> E["Simulated base stations<br/>and cameras"]
    E -->|"reports"| V["Fusion server<br/>(under test)"]
    X["Fault generator:<br/>delay, loss, errors"] -.-> E
    V --> C["Compare"]
    D --> C
    C --> K["Accuracy, delay,<br/>stability"]
```

#### Test Stages

| Stage | Setup | Purpose |
| :--- | :--- | :--- |
| **1. Module** | One step alone (for example, matching) | Find errors early |
| **2. Replay** | Recorded or simulated data at normal speed | Correct results |
| **3. Interface** | Simulated base stations, NEF, and NRF | Correct messages |
| **4. Load** | Many simulated base stations and targets | Limits and delay |
| **5. Failure** | Stop parts on purpose | Recovery |
| **6. Real radio** | Chamber, then field ([Section 8](#8-ota-testing-guide-for-isac)) | Complete system |

#### Test Cases

**A. Function**

| Test | Expected Result |
| :--- | :--- |
| One target seen by one base station | Correct position, one object ID |
| Same target seen by three base stations | **One** object, not three, and lower error |
| Target moves from one area to the next | Object ID stays the same |
| Two targets cross | IDs are not exchanged |
| No target | Report says "no object" |
| All base stations of an area fail | Report says "not available", **not** "no object" |
| Same input sent twice in separate runs | Same output both times |

**B. Interfaces**

| Test | Expected Result |
| :--- | :--- |
| Base station connects, changes its area, and disconnects | Server updates its list |
| Request for an area without coverage | Rejected with a clear reason |
| Request without permission | Rejected and logged |
| Request changed or cancelled while running | Settings updated; resources released everywhere |
| Each report type: once, periodic, event | Correct number and time of reports |
| Message with missing, wrong, or unknown content | Error reported; server continues |
| Base station sends a failure message | Server continues with others and lowers confidence |

**C. Load**

| Test | Expected Result |
| :--- | :--- |
| Increase base stations step by step | Delay stays within budget up to the planned number |
| Increase targets step by step | No sudden collapse |
| All reports arrive at the same moment | Handled within the delay budget |
| 120-150% of the planned load | **Controlled** reduction: important areas first, clear warning |
| Many requests at once | Fair handling; limit per application |

**D. Failure and recovery**

| Test | Expected Result |
| :--- | :--- |
| Stop the server process | Standby takes over; tracks return |
| Restart during tracking | Requests restored; no old targets shown as new |
| Lose the network link for 1, 10, and 60 s | Tracks continue or end correctly; no burst of old results |
| Clock jumps by 1 s | Detected; wrong times are not used |
| Storage full | Warning; live results continue |
| One base station sends wrong data | Limited effect (see [Section 8.12](#812-sensor-fusion-security-tests)) |

**E. Long run and updates**

| Test | Expected Result |
| :--- | :--- |
| Run for at least 72 hours with changing load | No growth in memory or delay |
| Software update during operation | Short, planned interruption or none |
| New AI model or settings | All tests repeated; old and new results compared |
| Return to the previous version | Works within the planned time |

#### Server KPIs

| KPI | How to Measure | Example Target |
| :--- | :--- | :--- |
| **End-to-end delay** | Measurement time to result, median and 99% | Within the delay budget |
| **Reports processed** | Per second, at the delay limit | Planned load + 50% |
| **Reports discarded** | Late or invalid / all | Below 5%, and always counted |
| **Duplicate objects** | Extra objects / real objects | Close to 0 |
| **ID changes** | Per track or per hour | Compare versions |
| **Recovery time** | Failure to first correct result | Set by the application |
| **Availability** | Working time / total time | Set by the application |
| **Honest status** | Failures reported as "no object" | **Zero** |

**The most important test:** make sure the server never reports an empty sky when it is actually blind. For drone detection, this error is worse than a clear failure message.

#### Tips for Reliable Tests

1. **Synchronize the clocks** of the test tools and the server; otherwise the delay results are wrong.
2. **Send data at a fixed rate,** even when the server is slow. If the test tool waits for the server, it hides the real delay.
3. **Record all input,** so that every error can be replayed.
4. **Use the output of your own simulation** ([Section 7.6](#76-suggested-simulation-plan), steps 5-8) as test input.

### 11.6 Related Work

| Source | What It Covers | Useful For |
| :--- | :--- | :--- |
| [2411.10138](https://arxiv.org/abs/2411.10138) (KOMSENS-6G project) | Architecture proposal with new network parts for processing sensing signals | Comparing with the 3GPP design |
| [2603.29146](https://arxiv.org/abs/2603.29146) | Sensing and AI at the network edge with open RAN applications, including a testbed | Edge location |
| [2512.06493](https://arxiv.org/abs/2512.06493) | Open-source framework for real-time AI on a GPU base station; about 0.08 ms framework delay per slot | Processing at the base station |
| [2410.22956](https://arxiv.org/abs/2410.22956) | Prototype with one-node, two-node, and network sensing, and synchronized data from several sensor types | Building a complete test system |

No public test specification for a Sensing Function or a sensor fusion server was found in this search. The test cases above are engineering guidance based on TS 23.137, TR 38.765, and common server testing practice.

### 11.7 Checklist

- [ ] Role is clear: radio fusion (SenF), multi-sensor fusion (application), or both
- [ ] Location chosen by delay, data volume, and coverage area
- [ ] Delay budget written down for every step
- [ ] Load at the busiest hour stays below 60-70%
- [ ] Standby solution exists, because the SenF cannot be changed during a request
- [ ] "No object", "failed", and "not covered" are three different answers
- [ ] Function, interface, load, failure, and long-run tests passed
- [ ] Security tests from Section 8.12 repeated on the complete server
- [ ] Every input can be recorded and replayed

---

## 12. Vendor Activities in Sensing and Fusion

This section shows what companies have **publicly announced** about ISAC and sensor fusion, and what may come next.

> **Please read first (checked December 2026):** most sources here are press releases or company articles. Performance numbers are **the companies' own claims**, not independent results, and test conditions differ, so **do not compare them directly**. Companies are listed alphabetically. A missing company or feature means only that no clear public source was found in this search, not that it does not exist. This is not a product recommendation.

### 12.1 Where Vendors Fit in the Sensing Chain

```mermaid
flowchart LR
    R["Radio and network<br/>Ericsson, Huawei, Nokia,<br/>Samsung, Tejas, ZTE"] --> P["Processing and fusion<br/>edge computing and AI"]
    Q["Chips and reference design<br/>Qualcomm"] --> R
    O["Other sensors<br/>cameras, acoustic, radar"] --> P
    P --> U["Users<br/>airports, public safety,<br/>operators"]
    T["Test equipment<br/>Keysight,<br/>Rohde and Schwarz"] -.->|"verifies"| R
```

### 12.2 Network and Chip Vendors

| Company | What Was Announced | Sensor Fusion Aspect | Stage |
| :--- | :--- | :--- | :--- |
| **Ericsson** | [ISAC System](https://www.prnewswire.com/news-releases/ericsson-brings-drone-detection-capabilities-to-mobile-networks-302926142.html) for drone detection (Nov 2026): multi-static, using several 5G sites, edge computing, and AI | Designed to complement radar and other sensors. A [demo in Poland](https://www.mobileeurope.co.uk/ericsson-play-aasseco-isac/) with Play and Asseco combined ISAC with **acoustic** detection | Small sensing-only pilots planned for 2027, wider use from 2028 |
| **Huawei** | A research system (BSense) was [tested on a live Huawei 5G-A base station](https://www.helpnetsecurity.com/2026/04/02/5g-drone-detection-system-research/) in Shanghai: 4.9 GHz, 100 MHz, up to 1,000 m | One base station; an AI model classifies complete flight paths. No clear public source on multi-sensor fusion was found | Field research; [Caixin](https://www.caixinglobal.com/2026-02-12/beijing-orders-telecom-overhaul-to-track-drones-in-lower-skies-102413765.html) reports the company is active in 5G-A sensing in China |
| **Nokia** | [Trial with KT](https://the-mobile-network.com/2026/12/kt-and-nokia-use-5g-ai-ran-to-detect-and-track-drones-in-urban-environments/) in dense urban Seoul (Dec 2026), extending AI-RAN to sensing | A [US defense contract](https://www.mobileeurope.co.uk/nokia-isac-us-military/) covers combining data from **multiple sensors** to track drones | Trial and development |
| **Qualcomm** | [Trial with Verizon](https://www.manilatimes.net/2026/09/14/tmt-newswire/globenewswire/verizon-leads-6g-momentum-with-nine-new-forum-members-and-successful-real-world-isac-and-ai-native-trials/2424635): **four synchronized transmission points**, 100-400 MHz of millimeter-wave spectrum, tracking a drone and vehicles during normal data service | Multi-node radio sensing; also showed [drone classification and digital twins](https://www.rcrwireless.com/20260226/6g/qualcomm-mwc-barcelona-2026) | Prototype and demonstration |
| **Samsung** | [Trial with Verizon](https://www.telecomstechnews.com/news/verizon-samsung-trial-ai-native-isac-sensing-on-vran/): one 5G base station, 40 MHz, and signals from six phones produced a **crowd-density map** | Uses several phones as signal sources; works *without* cameras | Trial |
| **Tejas Networks** | [Demonstration with Qualcomm](https://www.tejasnetworks.com/press-and-news/tejas-networks-and-qualcomm-jointly-demonstrate-6g-integrated-sensing-and-communications-isac-technology-at-india-mobile-congress-2026/) in India (Oct 2026): 5G base station that detects vehicles and drones | Sensing combined with AI analysis | Demonstration |
| **ZTE** | [Airport network in Dalian](https://www.zte.com.cn/global/about/news/ZTE-China-Unicom-Liaoning-and-Dalian-Changhai-Airport-launch-5G-A-ISAC-private-network-to-elevate-low-altitude-security-and-airport-safety.html) with China Unicom (Nov 2025); [10 millimeter-wave base stations in Nanjing](https://www.zte.com.cn/global/about/magazine/zte-technologies/2025/special-topic---5g-a-mmwave/special-topic---5g-a-mmwave/mmwave-isac-driving-low-altitude-economy.html) covering 10 km² | Dalian: edge AI fuses radio sensing with **video and map data**, including bird versus drone; the company claims up to 98% detection accuracy | Reported in daily operation (Dalian) |

### 12.3 Test Equipment Vendors

| Company | What Was Announced | Useful For |
| :--- | :--- | :--- |
| **Keysight** | [ISAC emulation](https://www.iotinsider.com/news/keysight-brings-multi-unmanned-aerial-vehicle-6g-sensing-into-the-lab) with a channel emulator (Nov 2026): hundreds of targets; monostatic, bistatic, and multistatic setups | Multi-node and fusion tests ([Sections 8.7](#87-bistatic-sensing-tests) and [8.9](#89-sensor-fusion-ota-tests)) |
| **Rohde & Schwarz** | [ISAC test platform](https://www.rohde-schwarz.com/us/solutions/wireless-communications-testing/wireless-standards/6g/integrated-sensing-and-communication-isac/integrated-sensing-and-communication-isac_257028.html) based on a radar echo generator; the [demo](https://www.electronicspecifier.com/news/tech-videos/rohde-schwarz-in-lab-6g-sensing-with-isac-test-platform/) used a 24-44 GHz front end and showed micro-Doppler signatures as an extension | Target simulation ([Section 8.1](#81-the-basic-idea)) and drone identification ([Section 8.11](#811-ai-target-identification-tests)) |

Check the frequency range before you choose equipment. A 24-44 GHz front end does not cover 3.5 or 7 GHz.

### 12.4 What Has Been Shown Publicly

**●** = described in the sources above  **○** = planned or stated as a goal  **–** = not found in this search

| Company | Several Nodes Combined | Fusion With Other Sensors | AI Classification | Live Service or Deployment |
| :--- | :---: | :---: | :---: | :---: |
| **Ericsson** | ● | ● (acoustic) | ● | ○ (2027 pilots) |
| **Huawei** | – | – | ● (research) | – |
| **Nokia** | –* | ○ | – | – |
| **Qualcomm** | ● | – | ● | – |
| **Samsung** | – | – | – | – |
| **Tejas Networks** | – | – | – | – |
| **ZTE** | ● | ● (video, maps) | ● | ● |

<sub>*The trial used several 5G base stations, but the source does not say whether their data was combined.</sub>

**What the table shows**

1. **Drones are the main first use,** which matches the Release 20 focus in 3GPP. Samsung's crowd map is an exception.
2. **Fusion with other sensors is still rare in public.** Only two companies here showed it, with acoustic and video data. No public LiDAR example was found.
3. **Fusion is mostly done outside the radio standard,** at the edge or in the application. This matches [Section 11.1](#111-where-it-sits).
4. **Comparable results are missing.** Several announcements give no range, accuracy, or false alarm numbers.

### 12.5 Possible Future Improvements

These are this guide's suggestions, based on the gaps above and in earlier sections. They are **not** vendor roadmaps.

```mermaid
flowchart LR
    A["Today<br/>Trials and pilots,<br/>mostly drones"] --> B["Next<br/>Several nodes,<br/>standard interfaces"]
    B --> C["Later<br/>Cameras, LiDAR, and UEs<br/>in one fusion system"]
    C --> D["6G vision<br/>Sensing as a normal<br/>network service"]
```

| Improvement | Why It Is Needed | Related Section |
| :--- | :--- | :--- |
| **Common test methods and KPIs** | Results cannot be compared today | [8.6](#86-what-to-measure) |
| **Fusion between vendors** | Real networks mix equipment; reports and confidence values must mean the same | [6.3](#63-where-fusion-happens) |
| **Standard interface for cameras and LiDAR** | Every project builds its own connection | [11.2](#112-how-it-interacts-with-other-parts) |
| **Published false alarm rates** | Detection rate alone says little | [7.5](#75-kpis-for-performance-and-efficiency) |
| **Security against false targets** | 3GPP will not specify a solution | [8.12](#812-sensor-fusion-security-tests) |
| **Proof at 7-15 GHz** | Most public examples use other bands | [7.7](#77-cmwave-7-15-ghz-considerations) |
| **Measured cost for users and energy** | Operators need a business case | [10](#10-sensing-and-communication-together) |

**Questions to ask a vendor**

1. What are the detection rate **and** the false alarm rate, for which target size and distance?
2. How many base stations were used, and how were they synchronized?
3. Does it work while users transmit data, and how much capacity does it cost?
4. Which report level is supported (points or objects), and is the interface standard?
5. How are other sensors connected, and who operates the fusion software?
6. What does the system report when it cannot sense?
7. Were the results checked by an independent party?

---

## 13. Conclusion

ISAC gives mobile networks a new ability: to **sense** the world as well as connect it. One base station alone has clear limits. It measures distance well but sideways position poorly, it can be blocked, and it can be fooled. **Sensor fusion is what turns separate, imperfect measurements into a result that people can trust.**

**Main lessons from this guide**

1. **Start simple.** Clutter suppression, 2D FFT, CFAR, angle estimation, weighted least squares, and a Kalman filter are a strong base. Add AI only where it clearly beats them.
2. **Geometry, alignment, and matching come before algorithms.** In the example of Section 9.4, a second node at the right angle reduced the error from 8.8 m to 1.4 m.
3. **Test with realistic signals.** TDD gaps, clutter, timing errors, and user traffic change the results. A simulation without them looks too good.
4. **More sensors do not always help.** Shared errors, wrong matches, or one bad node can make the fused result worse, or falsely confident.
5. **Honesty is a safety feature.** A system must say "unknown" or "cannot see" instead of guessing.
6. **Sensing must not harm communication.** Protect control channels, and measure the real cost in capacity and energy.
7. **Standards define the framework, not the fusion method.** Release 20 begins with base stations and drones. Fusion quality is where implementations will differ.

**What is still open:** public test standards for sensing, comparable field results, fusion between vendors, proven solutions at 7-15 GHz, standard connections for cameras and LiDAR, and protection against false targets.

**Next step for readers:** choose one scenario, follow the simulation plan in [Section 7.6](#76-suggested-simulation-plan), and compare every improvement with the *best single sensor*. Measured evidence, not complexity, should decide what goes into a real system.

---

## Disclaimer

**Purpose.** This document is for education and research only. It is not professional, engineering, safety, legal, or purchasing advice.

**Not an official document.** It is not published, reviewed, or approved by 3GPP, ETSI, or any company, university, or author mentioned. For official requirements, always use the original specifications.

**Accuracy.** The content was collected with care, but it may contain errors or become outdated. Several 3GPP documents and research papers used here are drafts or preprints. Many papers were reviewed only in part or by their abstract. Check the original source before you rely on any statement.

**Example values.** Numbers marked as examples, estimates, or calculated for this guide come from simplified models. They are not guaranteed performance and must not be used as acceptance limits without your own verification.

**Vendor information.** Company information comes from public sources in December 2026 and may have changed. Performance claims belong to the companies and were not verified. Mentioning a company or product is not a recommendation, and leaving one out is not a criticism.

**Trademarks and copyright.** All names, trademarks, papers, datasets, and specifications belong to their owners. Linked datasets and papers have their own licenses; check them before use.

**Safety and law.** Radio transmission, drone flights, security tests, and collection of personal data may need permission. You are responsible for following the laws and safety rules of your country. Do not use this guide as the only basis for a safety-critical system.

**AI assistance.** Parts of this document, including text, calculations, and summaries, were prepared with the help of an AI tool.

**No warranty.** The content is provided "as is", without warranty of any kind. The author is not liable for any loss or damage resulting from its use.

**Corrections are welcome.** If you find an error or an outdated link, please open an issue in this repository.
