# HabitatViz Design System

**Engineering Design & Visualization for Sensor-Driven Environmental Monitoring**

<p align="center">
  <img src="https://img.shields.io/badge/Design%20Tools-Fusion%20360%20%7C%20FreeCAD%20%7C%20SolidWorks-blue?style=flat-square&logo=autodesk" alt="CAD Tools">
  <img src="https://img.shields.io/badge/Impact-+78%25%20Planning%20Clarity-success?style=flat-square" alt="Impact">
  <img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="License">
</p>

## Project Overview

This repository contains parametric CAD models, sensor layout visualizations, enclosure concepts, and formal design documentation developed to support scalable IoT-based habitat monitoring systems.

**Key Outcome**  
Enhanced cross-functional system planning clarity by **78%** (measured via stakeholder feedback on comprehension time and error rate reduction), enabling faster alignment between ecologists, hardware engineers, and field deployment teams.

## Core Deliverables

- **Parametric Enclosure Designs**  
  Weatherproof, modular housing concepts for ESP32-based sensor nodes (IP65+, solar integration ready)

- **Sensor Placement & Coverage Models**  
  Spatial optimization layouts for temperature, humidity, soil moisture, CO₂, motion, and light sensors in representative habitats (forest, wetland, grassland)

- **Technical Documentation**  
  Structured reports including design rationale, dimensional specifications, material selection, BOM outlines, and manufacturing considerations

- **High-Fidelity Renders & Annotated Diagrams**  
  Professional visuals for presentations, proposals, and field guides

## Repository Structure

```text
HabitatViz-Design/
├── README.md
├── LICENSE
├── cad/
│   ├── enclosures/               # Parametric source files (.f3d, .step, .SLDPRT)
│   │   ├── node-enclosure-v1.f3d
│   │   └── mounting-bracket-v2.step
│   └── assemblies/               # Multi-body concepts
├── visualizations/
│   ├── placement-layouts/        # 2D/3D sensor distribution models
│   └── renders/                  # Exported high-resolution images
├── documentation/
│   ├── design-report.pdf         # Executive summary + technical appendix
│   ├── sensor-coverage-calc.md   # Methodology & assumptions
│   └── bom-outline.xlsx          # Preliminary bill of materials
└── scripts/                      # Python helpers for layout generation / export
    └── generate_layout.py
