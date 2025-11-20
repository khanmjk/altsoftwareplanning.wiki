This document outlines the logical data model used by the Software Management & Planning Tool. The model is designed to link organizational structures (Teams, People) with software architecture (Services, APIs) and strategic planning (Initiatives, Goals).

## Visual Overview

```mermaid
classDiagram
    direction TB

    %% --- CORE SYSTEM ROOT ---
    class SystemData {
        string systemName
        string systemDescription
        object attributes
    }

    %% --- ORGANIZATION DOMAIN ---
    class SeniorManager {
        string seniorManagerId
        string seniorManagerName
    }

    class SDM {
        string sdmId
        string sdmName
        string seniorManagerId
    }

    class Team {
        string teamId
        string teamName
        string teamIdentity
        int fundedHeadcount
        string[] engineers_refs
        object teamCapacityAdjustments
    }

    class Engineer {
        string name
        int level
        string currentTeamId
        boolean isAISWE
        string[] skills
    }

    class PMT {
        string pmtId
        string pmtName
    }

    %% --- ARCHITECTURE DOMAIN ---
    class Service {
        string serviceName
        string description
        string owningTeamId
        string[] platformDependencies
        string[] serviceDependencies
    }

    class API {
        string apiName
        string description
        string[] dependentApis
    }

    %% --- STRATEGY & PLANNING DOMAIN ---
    class Goal {
        string goalId
        string name
        string[] initiativeIds
    }

    class Initiative {
        string initiativeId
        string title
        string status
        boolean isProtected
        int planningYear
        object assignments
        object roi
    }

    class WorkPackage {
        string workPackageId
        string initiativeId
        string status
        object deliveryPhases
    }

    class Theme {
        string themeId
        string name
        string[] relatedGoalIds
    }

    %% --- RELATIONSHIPS ---
    
    %% Organizational Hierarchy
    SystemData *-- SeniorManager
    SystemData *-- SDM
    SystemData *-- Team
    SystemData *-- Engineer : allKnownEngineers
    
    SeniorManager "1" -- "*" SDM : manages
    SDM "1" -- "*" Team : manages
    Team "1" -- "*" Engineer : assigned (via currentTeamId)
    Team "1" -- "1" PMT : supported by

    %% Architectural Ownership
    SystemData *-- Service
    Team "1" -- "*" Service : owns
    Service *-- API : exposes
    Service --> Service : depends on
    
    %% Strategy & Roadmap
    SystemData *-- Goal
    SystemData *-- Initiative
    SystemData *-- Theme
    SystemData *-- WorkPackage

    Goal "1" -- "*" Initiative : parent of
    Theme "*" -- "*" Goal : aligns with
    Theme "*" -- "*" Initiative : tags
    
    Initiative "1" -- "*" WorkPackage : breaks down into
    Initiative "*" -- "*" Team : assignments (SDE Years)
    Initiative "*" -- "*" Service : impacts
```

## 1. Organizational Domain  
This domain models the hierarchy of people and teams responsible for delivery.

- **Senior Manager**: The top-level leadership node (e.g., VP, Director). They hold the budget and strategic direction for a grouping of **SDMs (Software Development Managers)**.  
- **SDM (Software Development Manager)**: Responsible for one or more Teams. They are the primary owner of personnel management and delivery execution.  
- **Team (2-Pizza Team)**: The fundamental unit of delivery.  
  - **Attributes**: Holds a `fundedHeadcount` (budget) and a list of actual engineers.  
  - **Capacity**: Contains `teamCapacityAdjustments` to configure leave, overheads, and AI productivity gains used in forecasting.  
- **Engineer**: The individual contributor.  
  - **Source of Truth**: All engineers are stored in a global roster (`allKnownEngineers`).  
  - **Assignment**: Engineers are linked to a Team via `currentTeamId`.  
  - **AI/Human**: The `isAISWE` flag differentiates human engineers from AI agents (**AISWE = AI Software Engineer**).  
- **PMT (Product Management Technical)**: Product managers aligned with specific teams or areas.

---

## 2. Architecture Domain  
This domain models the software assets and their technical dependencies (Conway's Law).

- **Service**: A deployable unit of software (microservice, monolith, app).  
  - **Ownership**: Must be owned by exactly one Team.  
  - **Dependencies**: Tracks:  
    - `serviceDependencies` (upstream/downstream)  
    - `platformDependencies` (e.g., **AWS (Amazon Web Services) S3 (Simple Storage Service)**, **Kafka (Apache Kafka)**)  
- **API (Application Programming Interface)**: Public interfaces exposed by a Service. Used to map granular dependencies between services.

---

## 3. Strategy & Planning Domain  
This domain models the “Why” and “When” of software delivery.

- **Goal**: A high-level strategic objective (e.g., “Expand to EU Market”).  
- **Theme**: A cross-cutting category (e.g., “Security”, “Tech Debt”, “User Growth”) used for investment distribution analysis.  
- **Initiative**: A specific project or feature to be delivered within a `planningYear`.  
  - **Assignments**: Links Team IDs to **SDE-Year (Software Development Engineer-Year)** estimates (e.g., `{teamId: "team-A", sdeYears: 1.5}`). This allows one initiative to impact multiple teams.  
  - **Status**: Tracks workflow state (`Backlog`, `Committed`, `Completed`).  
  - **ATL/BTL**: In the Year Plan view, initiatives are calculated as:  
    - **ATL (Above The Line)** = funded  
    - **BTL (Below The Line)** = unfunded  
    based on Team capacity.  
- **Work Package**: A detailed breakdown of an Initiative, often used for execution tracking (phases, dependencies).

---

## 4. Capacity Configuration  
The system uses a configuration object to calculate the **Net Project Capacity** for teams.

- **Global Constraints**: Public holidays and organization-wide events (e.g., hackathons).  
- **Leave Types**: Standard defaults for annual, sick, and study leave.  
- **Team Adjustments**: Per-team overrides for:  
  - overhead (meetings/admin)  
  - variable leave impact (e.g., maternity)  
  - productivity gains from AI tools