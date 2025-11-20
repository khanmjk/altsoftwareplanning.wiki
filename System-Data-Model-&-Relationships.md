# Core Data Model & Architecture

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