# Architecture

## 🏗️ Overview

DEEP is organized in modular components, each responsible for a specific layer of the simulation.

---

## 🔹 Main Program

**File:** `00 DEEP.f90`

Responsibilities:

* Input/output management
* Simulation scheduling
* Execution control

---

## 🔹 District Layer

**File:** `01 District.f90`

Acts as the central container:

* Buildings
* Thermal grids
* Schedules
* Materials

---

## 🔹 Building Complex

Handles:

* Geometry and zoning
* Internal gains
* Energy demand

---

## 🔹 Thermal Grid

* District heating and cooling networks
* Hydraulic behaviour
* Network demand

---

## 🔹 Thermal Plants

* Heat pumps
* Storage systems
* Renewable integration

---

## 🔹 Thermal Stations

* Building-network interface
* Substations

---

## 🔹 Utilities

* Weather handling
* Constants
* Logging

---
