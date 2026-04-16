# Getting Started

## ⚙️ Requirements

* Fortran compiler (Intel Fortran Compiler (IFX) 2025.3.1)
* MATLAB (optional for post-processing)

---

## 🚀 Running a Simulation

1. Prepare input JSON files
2. Run the executable
4. Analyze outputs


# DEEP – District Energy Simulation Platform

Version: v1.0

---

## 📌 Overview

DEEP is a simulation framework for the analysis and design of district-scale energy systems, including buildings, HVAC systems, and thermal networks.

This package contains a ready-to-use executable together with example cases and input data.

---

## 📦 Contents

* `bin/`
  Compiled executable (DEPT.exe)

* `examples/`
  Example case studies with supporting data (structures, schedules), project input file, run.bat file and test results

* `data/`
  Supporting datasets (materials, weather, etc.)

* `LICENSE`
  Software license

---

## ▶️ Getting Started

1. Extract the ZIP file
2. Open the main folder
3. Navigate to the example case study folder (under `examples/`)
4. Run:

   ```
   run.bat
   ```
5. Results are generated in the case study folder
6. Check your results in the case study `results/` folder (optional, for reproducibility)
7. Open Matlab and naviage to `Matlab/` folder
8. Load results in Matlab using analyze_buildings.m, analyze_DHC_network.m

---

## ⚙️ Requirements

* Windows OS
* No additional software installation required

---

## 🧪 Example

The provided example demonstrates:

* Building energy demand calculation
* District heating/cooling interaction
* System-level simulation

---

## ⚠️ Notes

* Input files must follow the expected structure
* Paths are relative to the main folder
* Performance depends on case complexity

---

## 🔄 Known Limitations

* Initial release: features and validation are still evolving
* Limited error handling for invalid inputs

---

## 📬 Feedback

For questions, issues, or contributions:

* https://github.com/marcelloa/deep-district-energy

---

## 📄 License

This software is distributed under the terms of the LICENSE file included in this package.

---



## 📂 Typical Workflow

```text
Edit input → Run simulation → Analyze results
```

---

## 🧪 Post-processing

Use MATLAB scripts to:

* Load results
* Plot outputs
* Analyze performance

---

## ⚠️ Notes

* Ensure input consistency
* Check paths and dependencies
* Validate results

---
