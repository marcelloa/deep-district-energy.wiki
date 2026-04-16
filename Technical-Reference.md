# Technical Reference

## Overview
The DEEP input model is structured as a hierarchical JSON file describing:

- Simulation settings
- Buildings
- Thermal networks
- Substations
- Energy centres

## Conceptual Structure

```text
Project
├── Scheduler
├── Position
├── Buildings
│   └── Units
├── Thermal Grid
│   ├── Connections
│   ├── Pipes
│   ├── Substations
│   └── Energy Centres
```

## Navigation

- [Input Structure](Input-Structure)
- [Buildings](Buildings)
- [Thermal Grid](Thermal-Grid)
- [Substations](Substations)
- [Energy Centres](Energy-Centres)
