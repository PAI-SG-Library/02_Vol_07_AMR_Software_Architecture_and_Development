<!-- PAI-SG-LINKS:BEGIN -->
## Project Links

- [Project Portal](https://statera-library.github.io/#repo-02_vol_07_amr_software_architecture_and_development)
- [Statera Library Portal](https://statera-library.github.io/)
<!-- PAI-SG-LINKS:END -->

## About This Volume

**AMR Software Architecture and Development** presents a systems-engineering approach to the software required to build, operate, maintain, and scale autonomous mobile robots (AMRs). Across an introduction and twenty-five technical chapters, the volume connects ROS 2 fundamentals with modular software architecture, real-time control, distributed communication, perception and navigation stacks, GPU acceleration, simulation, automated development workflows, fleet management, cybersecurity, and operational validation. It emphasizes clear interfaces, predictable execution, reproducibility, and the separation of AI-driven capabilities from independently validated safety functions.

The **Introduction** establishes the role of software within an AMR, surveys modern robot software stacks, and describes engineering workflows that connect real-time control, AI inference, cloud and edge resources, safety, reliability, teams, and development tools. **ROS2 Foundations** introduces the ROS 2 architecture, nodes and topics, services and actions, packages and workspaces, `tf2` coordinate frames, communication debugging, and industrial AMR usage. **Robot Software Architecture** then examines modular and layered designs, perception–planning–control pipelines, event-driven and service-oriented approaches, distributed computing, architecture patterns, and a reference software architecture for AMRs.

**Node and Message Design** focuses on component boundaries, custom ROS 2 messages, topic structures, service and action interfaces, real-time message handling, node lifecycle management, and communication diagnostics. **Middleware and DDS** examines Data Distribution Service principles, ROS 2 middleware, Fast DDS and Cyclone DDS, quality-of-service (QoS) profiles, real-time data transport, distributed communication, performance optimization, and monitoring. These chapters explain how data contracts, scheduling decisions, and communication behavior affect the reliability of the complete robot system.

**Real-Time Systems** introduces real-time operating systems and Linux real-time options, task scheduling, latency, determinism, periodic control loops, communication timing, profiling, and field examples. **Robot Control Software** covers drive interfaces, CAN and EtherCAT integration, PID and motion control, emergency-stop interfaces, drive-by-wire concepts, control-system testing, and debugging. The discussion distinguishes the functions of application software from the independently engineered and validated mechanisms needed for functional safety.

**Perception Software** addresses camera and LiDAR drivers, sensor preprocessing, object detection, multimodal fusion, AI inference, performance optimization, and debugging. **Navigation Stack** integrates localization and map interfaces, global and local planners, costmaps, obstacle processing, path tracking, behavior-tree navigation, the Navigation2 framework, and performance diagnostics. **Multi Threading and Concurrency** examines asynchronous execution, ROS 2 callback groups and executors, thread synchronization, deadlocks, race conditions, and profiling. Together, these topics connect algorithmic capability with execution behavior under resource and timing constraints.

The acceleration chapters introduce **GPU Acceleration**, including parallel computing, GPU-based perception pipelines, memory movement, multi-GPU edge systems, profiling, and applied examples. **CUDA and TensorRT** focuses on CUDA programming, kernel optimization, TensorRT inference engines, model optimization, FP16 and INT8 quantization, real-time inference, Jetson deployment, and debugging. These methods are presented as workload-dependent engineering choices requiring measurements of throughput, latency, memory consumption, energy, and numerical accuracy rather than assumed performance improvements.

**Docker and Containerization** examines container fundamentals, ROS 2 and GPU containers, multi-container systems, Docker Compose, orchestration, monitoring, and production deployment. **CI CD for Robotics** develops version control practices, automated builds and tests, ROS 2 continuous integration, container-based delivery, over-the-air deployment, continuous validation, and industrial examples. **Simulation Workflows** considers simulation-driven development, digital twins, sensor and physics models, scenario testing, multi-robot experiments, sim-to-real transfer, and validation. **Gazebo and Isaac Sim** expands on simulation platforms, robot descriptions and URDF, simulated sensors, AI training, multi-robot and fleet scenarios, performance tuning, and simulation debugging.

The operational diagnostics chapters cover **Logging and Debugging** through structured runtime logs, ROS 2 tooling, performance profiling, distributed-system diagnostics, AI and perception failures, field investigation, and troubleshooting checklists. **Data Recording and Replay** introduces ROS 2 bag files, multi-sensor acquisition, synchronization, deterministic reproduction where feasible, field-data management, storage and compression, and data-quality checks. **OTA and Remote Update** addresses software, firmware, and AI model updates, authenticated and secure delivery, rollback and recovery, fleet-wide rollout, validation, and deployment case studies. These functions support traceable changes and reproducible investigation across deployed robots.

**RMS and FMS** introduces robot and fleet management architectures, task assignment, scheduling, traffic and collision management, operational dashboards, cloud–edge coordination, hospital and factory use cases, and fleet debugging. **Cloud and Edge Integration** examines workload partitioning, streaming data, message brokers, remote AI inference, fleet analytics, synchronization, latency, bandwidth, and deployment patterns. **Cybersecurity for AMR** considers network security, authentication, access control, secure boot, firmware protection, OTA and cloud security, AI model and data protection, incident response, recovery, and security testing. Network failures and cloud dependencies must be assessed without assuming that remote services can replace time-critical onboard functions.

**Testing and Validation** describes unit and integration tests, hardware-in-the-loop verification, simulation-based validation, field testing, performance and stress measurement, safety and reliability evaluation, and test automation. **Industrial Software Case Studies** applies these practices to warehouse and hospital robots, towing AMRs, outdoor patrol platforms, ground-penetrating radar (GPR) inspection robots, fleet management, cloud-connected robots, and field-failure analysis. **Scalable AMR Software Platforms** investigates modular reuse, low-, mid-, and high-tier architectures, multi-robot scalability, cloud-native systems, product-line management, and long-term platform evolution.

**Future Robot Software** concludes with AI-native robotics stacks, embodied AI, autonomous agent frameworks, cloud-native ecosystems, real-time world models, humanoid software, and questions concerning the integration of general-purpose AI with robotics. As part of the **Statera Library**, this volume supports the **Physical AI Spider Grid (PAI-SG)** knowledge ecosystem by connecting practical ROS 2 and industrial robotics engineering with the software infrastructure needed for reliable, secure, and maintainable intelligent machines.

---

# Statera Working Group — Physical AI Knowledge Initiative

## About This Working Group

The **Statera Working Group** is an open technical knowledge initiative dedicated to building a systematic body of knowledge around **Physical AI, autonomous robotics, embodied intelligence, robot software, AI infrastructure, and intelligent mobility systems**.

Its repositories are structured as technical manuscripts, reference architectures, engineering studies, and conceptual books that connect foundational AI and robotics research with practical systems engineering. Coordinated by **Richard Minsoo Go**, the initiative encourages reproducible experiments, engineering education, and interdisciplinary technical collaboration.

The scope includes perception, navigation, motion control, robot software, real-time computing, simulation, autonomous agents, data infrastructure, and the integration of intelligent machines into industrial and other real-world environments.

---

## Physical AI Spider Grid (PAI-SG)

![Physical AI Spider Grid](assets/Spider_Grid.png)

The **Physical AI Spider Grid (PAI-SG)** explores an interconnected knowledge and engineering ecosystem linking autonomous machines, **Edge AI**, **On-Premise AI**, **Cloud AI**, mobility platforms, and enterprise intelligence. Its objective is to connect advanced AI methods with reliable, deployable physical systems.

**Edge AI** supports low-latency sensing, perception, localization, navigation, inference, planning, and control close to the robot. **On-Premise AI** supports shared computing, model development, data infrastructure, simulation, digital twins, fleet management, and site-level integration. **Cloud AI** extends the ecosystem toward large-scale learning, foundation models, distributed knowledge, and cross-domain applications.

AMR software architecture connects these layers through well-defined interfaces, robust messaging, deployment pipelines, synchronized data, and observable operational behavior. Safety-critical functions require appropriate isolation and validation, while cloud and AI services must be integrated with explicit handling of latency, cybersecurity, degraded operation, and recovery.

---

## Global Collaboration

The Statera Working Group welcomes collaboration among AI researchers, robotics and software engineers, universities, developers, and organizations interested in Physical AI. Shared technical knowledge, reference implementations, reproducible results, and feedback from real deployments can help advance interdisciplinary research and practical engineering.

---

## Research, Contribution, and Donation

These repositories support technical education, research experimentation, and open knowledge exchange. Researchers and practitioners interested in collaborative research, software and architecture contributions, system integration, or supporting this knowledge initiative through sponsorship or donation are welcome to make contact.

---

## Contact

**Richard Minsoo Go**  
Statera Working Group

**Personal / Research Contact:**  
[gominsoo888@gmail.com](mailto:gominsoo888@gmail.com)

**Professional / Business Contact (Hills Robotics):**  
[minsoo.go@hillslogis.com](mailto:minsoo.go@hillslogis.com)

**LinkedIn:**  
[Richard Minsoo Go](https://www.linkedin.com/in/ACoAAE9zpOEBysVwMVitPiTSBZFTYakIHHJ9yEo)

---

**Physical AI Spider Grid (PAI-SG)**  
*Connecting Physical Intelligence — From Edge to Collective Intelligence — For a Smarter Real World*

**Many Robots · One Intelligence · A Smarter Tomorrow**
