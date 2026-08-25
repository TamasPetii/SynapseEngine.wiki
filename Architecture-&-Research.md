# Research & Architecture

Welcome to the research documentation of the Synapse Engine. This project was built to explore and benchmark modern rendering techniques, moving away from traditional object-oriented paradigms to solve the performance bottlenecks of managing millions of entities.

Below you will find the architecture presentation and the official research paper detailing the custom Segmented Data-Oriented ECS and the GPU-driven hierarchical culling architecture.

---

## Architecture Presentation

This presentation provides a high-level visual overview of the engine's data flow, the Meshlet generation process, and the performance benchmark comparisons between the traditional vertex pipeline and the modern mesh shader pipeline.

<div align="center">

Click the image below to view the full presentation in your browser:

[![Architecture Presentation Preview](https://github.com/user-attachments/assets/96bc456b-00ee-4f03-96ed-d74ba77af4c6)](https://github.com/TamasPetii/SynapseEngine/blob/main/Docs/Presentations/SynapseEnginePresentation_20260825.pdf)

</div>

---

## Official Research Paper

**Title:** High-Performance GPU-Driven Rendering and Hierarchical Culling Architecture with Segmented Data-Oriented Entity-Component-System and Mesh Shader Support<br>
**Authors:** Péter Tamás and András Fridvalszky<br>
**Published:** Twelfth Hungarian Conference on Computer Graphics and Geometry, Budapest, 2026

This paper details the core architecture of the engine, including the 3-stage data-oriented model pipeline, the eight-bucket indirect draw command system, and the implementation of Frustum, Hi-Z occlusion, Cone, and Zero-pixel-triangle culling.

<div align="center">

Click the image below to read the full research paper:

[![Research Paper Preview](https://github.com/user-attachments/assets/0be38ce0-14f7-42dc-9262-2f5476253786)](https://github.com/TamasPetii/SynapseEngine/blob/main/Docs/Papers/Grafgeo_High_Performance_Gpu_Driven_Rendering.pdf)

</div>