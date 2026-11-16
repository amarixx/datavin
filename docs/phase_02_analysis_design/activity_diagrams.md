# Activity Diagrams — Stat Thesis

## 1. Introduction

This document describes the main activity workflows of the Stat Thesis platform.

Activity diagrams represent the sequence of actions, decisions, alternative paths, and error-handling processes performed by users and the system.

Three major workflows are modeled:

1. Automated Statistical Analysis
2. Specialist-Assisted Analysis
3. Supervisor Report Review

## 2. Activity Diagram 1 — Automated Statistical Analysis

### Description

This workflow describes how a student uploads a research dataset, selects a statistical test, executes an analysis, reviews the results, and exports a report.

### Main Activities

1. Student authentication.
2. Research project selection or creation.
3. Dataset upload or selection.
4. File format and validity checking.
5. Dataset parsing and variable detection.
6. Statistical test selection.
7. Variable selection and analysis configuration.
8. Input validation.
9. Statistical assumption checking.
10. Statistical procedure execution.
11. Results and interpretation generation.
12. Report generation and download.
13. Optional supervisor sharing.

### Activity Diagram

```mermaid
flowchart TD
    A([Start]) --> B[Student signs in]
    B --> C{Authentication successful?}
    C -->|No| D[Display login error]
    D --> E{Retry login?}
    E -->|Yes| B
    E -->|No| Z([End])

    C -->|Yes| F[Open research project]
    F --> G{Project exists?}
    G -->|No| H[Create research project]
    H --> I[Open project]
    G -->|Yes| I

    I --> J{Use existing dataset?}
    J -->|Yes| K[Select uploaded dataset]
    J -->|No| L[Upload Excel or SPSS file]

    L --> M{Supported file format?}
    M -->|No| N[Display unsupported format error]
    N --> O{Upload another file?}
    O -->|Yes| L
    O -->|No| Z

    M -->|Yes| P[Validate file size and readability]
    P --> Q{File is valid?}
    Q -->|No| R[Display validation errors]
    R --> O
    Q -->|Yes| S[Parse dataset and detect variables]

    S --> T{Dataset structure is usable?}
    T -->|No| U[Display data structure errors]
    U --> V{Correct data or upload another file?}
    V -->|Yes| L
    V -->|No| Z
    T -->|Yes| K

    K --> W[Preview dataset and variables]
    W --> X[Select statistical test]
    X --> Y[Select variables and enter study design information]
    Y --> AA[Validate analysis inputs]

    AA --> AB{Inputs complete and compatible?}
    AB -->|No| AC[Display missing or incompatible inputs]
    AC --> AD{Edit analysis inputs?}
    AD -->|Yes| X
    AD -->|No| Z

    AB -->|Yes| AE[Check applicable statistical assumptions]
    AE --> AF{Assumptions acceptable?}

    AF -->|No or uncertain| AG[Display warnings and limitations]
    AG --> AH{Continue with warnings?}
    AH -->|No| AI{Change test or variables?}
    AI -->|Yes| X
    AI -->|No| Z
    AH -->|Yes| AJ[Record acknowledged warnings]

    AF -->|Yes| AK[Prepare analysis execution]
    AJ --> AK

    AK --> AL[Execute statistical procedure]
    AL --> AM{Execution successful?}
    AM -->|No| AN[Display analysis error and preserve input data]
    AN --> AO{Retry or request specialist help?}
    AO -->|Retry| AA
    AO -->|Specialist request| AP[Create specialist request]
    AO -->|Cancel| Z
    AP --> Z

    AM -->|Yes| AQ[Save analysis results]
    AQ --> AR[Generate statistical tables]
    AR --> AS[Generate interpretation]
    AS --> AT{Interpretation generated?}

    AT -->|No| AU[Display numerical results with interpretation warning]
    AT -->|Yes| AV[Display results and interpretation]
    AU --> AW[Select report format]
    AV --> AW

    AW --> AX{Word or PDF?}
    AX -->|Word| AY[Generate Word report]
    AX -->|PDF| AZ[Generate PDF report]

    AY --> BA{Report generated?}
    AZ --> BA

    BA -->|No| BB[Display report generation error]
    BB --> BC{Retry or choose another format?}
    BC -->|Retry| AW
    BC -->|Cancel| Z

    BA -->|Yes| BD[Download report]
    BD --> BE{Share report with supervisor?}
    BE -->|Yes| BF[Grant access to selected supervisor]
    BE -->|No| Z
    BF --> BG[Record sharing permission]
    BG --> Z([End])
