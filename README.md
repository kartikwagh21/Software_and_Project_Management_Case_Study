# RoadReport — Crowdsourced Road Defect Reporting and Repair Tracking

**Course:** Software Engineering & Project Management (B.Tech CSE 2025–29, Semester III — ITM Skills University, School of Future Tech)  
**Case Study:** No. 25 — RoadReport  
**Scope:** Ten-Week Rapid Application Development (RAD) Pilot Documentation & Engineering Package

---

## 1. Project Overview

RoadReport enables citizens to report potholes with photographs and GPS locations while ensuring public works contractors are paid **only after independent repair verification** using a before-and-after photograph pair. Because crowdsourced reports introduce operational noise—duplicate submissions, four-angle photographs of the same crater, GPS lag up to ~60 metres from moving vehicles, and coordinated daily complaints along one stretch for political leverage—the pilot engineering design turns noisy submissions into structured, verifiable, and auditable work orders within a strict ten-week evaluation window before annual municipal funds are committed.

---

## 2. Case Study Objectives

1. **Process Model & SDLC:** Compare RAD vs. Prototyping, justify **RAD** (with bounded exploratory spikes) for the ten-week pilot, explicitly name what the pilot leaves untested, and specify what must change for production.
2. **Project Tracking & Control:** Compute all seven mandatory Week-6 Earned Value Management (EVM) metrics (`CV`, `SV`, `SPI`, `CPI`, `EAC`, `VAC`, `TCPI`) from the official baseline (`BAC = ₹48 lakh`, `PV = ₹28.8 lakh`, `EV = ₹24.0 lakh`, `AC = ₹31.2 lakh`) and issue an evidence-backed **Conditional Rescope** recommendation with explicit Stop triggers.
3. **Requirements Engineering:** Specify stakeholder roles, functional/non-functional requirements, the **25 m / 14-day non-transitive clustering rule** (`< 5%` incorrect merges, `< 10%` missed merges), prioritisation logic, repair verification controls, and non-silencing abuse handling.
4. **Software Design & UML:** Produce a simple layered modular architecture, an 11-class UML domain model, an image-handling and clustering decision pipeline, and a work-order workflow enforcing independent payment authorisation.
5. **Testing & Quality Assurance:** Define a six-level testing strategy, 17 clustering/adversarial test cases plus 3 verification-gate tests (all marked `Pending` / `Not Executed`), independent accuracy measurement formulas, and GPS-drift / multi-angle field protocols.
6. **Project Management:** Deliver a hierarchical 10-phase WBS, a dependency-consistent ten-week Gantt chart leading to a formal Go/No-Go decision, and a 12-item Risk Register highlighting political channel misuse controls.

---

## 3. Repository Structure

```text
Software Case Study/
├── Software Case Study.pdf                      # Official university case study problem statement
├── case_study.md                                # Project specification & rubric guidelines
├── README.md                                    # Project overview, navigation, and assumptions (this file)
├── RoadReport_Complete_Documentation.pdf        # Compiled 33-page dossier containing all 6 deliverables & diagrams
├── docs/
│   ├── pilot_process_justification.pdf          # Deliverable 1: RAD vs Prototyping & pilot non-goals
│   ├── earned_value_management.pdf              # Deliverable 2: Week 6 EVM analysis & Conditional Rescope decision
│   ├── software_requirements_specification.pdf  # Deliverable 3: SRS, 25m/14d clustering & abuse rules
│   ├── software_design_and_uml.pdf              # Deliverable 4: Architecture, UML Class Diagram & workflows
│   ├── test_design_and_quality_assurance.pdf    # Deliverable 5: QA strategy, test cases & accuracy metrics
│   └── project_plan_and_risk_register.pdf       # Deliverable 6: WBS, 10-week Gantt chart & Risk Register
└── diagrams/
    ├── evm_week6_chart.svg / .png               # Week 6 EVM comparison & performance indices chart
    ├── system_architecture.svg / .png           # Modular 3-layer system architecture
    ├── class_diagram.svg / .png                 # 11-class UML domain model
    ├── image_pipeline.svg / .png                # Citizen image validation & 25m/14d clustering pipeline
    ├── work_order_workflow.svg / .png           # Work-order lifecycle & independent payment gate
    └── pilot_gantt.svg / .png                   # Ten-week RAD pilot schedule & milestones (W1–W10)
```

---

## 4. Deliverables Summary

| Deliverable | File | Core Highlights |
|---|---|---|
| **1. Pilot Process Justification** | [pilot_process_justification.pdf](docs/pilot_process_justification.pdf) | Selects **RAD** over pure Prototyping; defines 6 in-scope pilot proofs, 6 explicit non-goals, and production re-engineering gaps. |
| **2. Earned Value Management** | [earned_value_management.pdf](docs/earned_value_management.pdf) | `CV = -₹7.2L`, `SV = -₹4.8L`, `SPI = 0.833`, `CPI = 0.769`, `EAC = ₹62.4L`, `VAC = -₹14.4L`, `TCPI = 1.429` -> **Conditional Rescope** + Stop gates. |
| **3. Software Requirements Spec** | [software_requirements_specification.pdf](docs/software_requirements_specification.pdf) | 5 roles, `FR-01`–`FR-22`, `NFR-01`–`NFR-09`, non-transitive 25 m / 14 d clustering (`< 5%` / `< 10%`), spam-immune prioritisation, non-silencing abuse handling. |
| **4. Software Design & UML** | [software_design_and_uml.pdf](docs/software_design_and_uml.pdf) | 11-component modular monolith, 11-class UML diagram, image pipeline (noting perceptual hash cannot prove multi-angle similarity), work-order payment gate. |
| **5. Test Design & QA** | [test_design_and_quality_assurance.pdf](docs/test_design_and_quality_assurance.pdf) | 6 test levels, `TC-CL-01`–`TC-CL-17` + `TC-VR-01`–`TC-VR-03` (all `Pending` / `Not Executed`), independent accuracy formulas, error-preference rationale. |
| **6. Project Plan & Risk Register** | [project_plan_and_risk_register.pdf](docs/project_plan_and_risk_register.pdf) | WBS `1.0`–`10.0`, logical 10-week schedule (`M1`–`M6`), 12 risks (`R-01`–`R-12`) with political-misuse mitigation deep dive. |

---

## 5. How to View the Diagrams

- **Raster Previews:** High-resolution `@2x` `.png` files for all six diagrams reside in [`diagrams/`](diagrams/) for immediate viewing across any image viewer or editor.
- **Scalable Vector Diagrams:** Crisp `.svg` vector versions sit alongside every `.png` inside [`diagrams/`](diagrams/).
- **Embedded in Documentation:** All six individual PDFs in [`docs/`](docs/) and the consolidated dossier [RoadReport_Complete_Documentation.pdf](RoadReport_Complete_Documentation.pdf) embed the vector SVG diagrams directly at full print fidelity.

---

## 6. Key Engineering Assumptions and Pilot Limitations

1. **Design Assumptions Clearly Labelled:** Because the official case study specifies the `25 m / 14-day` auto-merge rule without mandating exact drift buffers, file limits, or priority weights, the **`25–75 m` manual review buffer**, **`gps_accuracy_m > 50 m` uncertainty threshold**, **`10 MB` image ceiling**, **`48 h` EXIF clock-skew threshold**, and the **weighted `PriorityScore` formula** are explicitly documented as **Pilot Design Assumptions** in Deliverable 3.
2. **Pilot vs. Production Boundary:** A successful ten-week pilot validates workflow mechanics, independent verification, abuse isolation, and clustering accuracy on pilot samples; it **does not** establish city-wide scalability, 24/7 operational SLAs, VAPT security certification, or live banking/ERP disbursement integration.
3. **Verification & Test Status:** RoadReport is presented as a complete SE&PM engineering specification and pilot plan; no application code has been executed and all test cases remain explicitly marked **Pending / Not Executed**.
4. **Error-Type Preference:** Minimising incorrect merges (`< 5%`) strictly takes precedence over minimising missed merges (`< 10%`) so distinct potholes are never silently merged and lost from repair tracking.
