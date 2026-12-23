# sensor-fusion-papers-datasets

# Sensor Fusion in Integrated Sensing and Communication (ISAC): Research Papers & Datasets

A curated reference guide covering open-source datasets, multimodal fusion architectures (RF + Vision/LiDAR), 
cooperative multi-node RF sensing, AI/ML methods for ISAC, and foundational standardization documents for 6G ISAC environments.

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
