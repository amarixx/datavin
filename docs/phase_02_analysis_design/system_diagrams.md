# System Architecture — Stat Thesis

## 1. Introduction

This document describes the proposed high-level system architecture of Stat Thesis.

The architecture defines the main software components, their responsibilities, and the relationships between them.

The platform is designed as a web-based application with automated statistical analysis and specialist-assisted analysis capabilities.

## 2. Architecture Overview

The proposed architecture consists of the following main layers:

1. Presentation Layer
2. Application Layer
3. Statistical Processing Layer
4. Data Layer
5. File Storage Layer

## 3. System Architecture Diagram

```mermaid
flowchart TB

    subgraph USERS["System Users"]
        ST["Student"]
        SU["Thesis Supervisor"]
        SP["Statistical Specialist"]
        AD["Administrator"]
    end

    subgraph PRESENTATION["Presentation Layer"]
        WEB["Web Frontend"]
        AUTH_UI["Authentication Interface"]
        DASH["Role-Based Dashboards"]
    end

    subgraph APPLICATION["Application Layer - Backend"]
        API["API Gateway / Backend API"]
        AUTH["Authentication and Authorization"]
        PROJECT["Research Project Management"]
        DATASET["Dataset Management"]
        ANALYSIS["Analysis Management"]
        REQUEST["Specialist Request Management"]
        SHARE["Report Sharing Management"]
        REPORT["Report Generation"]
        ADMIN["Administration Module"]
    end

    subgraph PROCESSING["Statistical Processing Layer"]
        IMPORT["Excel / SPSS File Importer"]
        VALIDATE["Data Validation"]
        ENGINE["Statistical Computation Engine"]
        INTERPRET["Result Interpretation"]
    end

    subgraph DATA["Data Layer"]
        DB[("Relational Database")]
        STORAGE[("Private File Storage")]
    end

    ST --> WEB
    SU --> WEB
    SP --> WEB
    AD --> WEB

    WEB --> AUTH_UI
    WEB --> DASH
    WEB --> API

    API --> AUTH
    API --> PROJECT
    API --> DATASET
    API --> ANALYSIS
    API --> REQUEST
    API --> SHARE
    API --> REPORT
    API --> ADMIN

    DATASET --> IMPORT
    IMPORT --> VALIDATE
    VALIDATE --> ENGINE
    ANALYSIS --> ENGINE
    ENGINE --> INTERPRET

    PROJECT --> DB
    AUTH --> DB
    ANALYSIS --> DB
    REQUEST --> DB
    SHARE --> DB
    ADMIN --> DB
    DATASET --> STORAGE
    REPORT --> STORAGE
    REQUEST --> STORAGE

    ENGINE --> DB
    INTERPRET --> DB
