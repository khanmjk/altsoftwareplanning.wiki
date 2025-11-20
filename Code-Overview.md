## Architecture Overview

The application is a client-side **SPA (Single Page Application)** designed for software engineering management. It helps users model:

- **Organizations** (teams, engineers)  
- **Architecture** (services, APIs)  
- **Planning** (initiatives, roadmaps)

### Frontend Only
- There is no server-side code.  
- All logic resides in the browser.  
- Data persistence is handled via `localStorage`.

### Vanilla JS + Libraries
- Built with vanilla JavaScript using the **ES6 (ECMAScript 2015)** modules pattern.  
- No framework such as React or Vue.  
- Uses specialized libraries for heavy lifting:
  - **D3.js**: For complex visualizations (force-directed graphs, org charts).  
  - **Chart.js**: For dashboard widgets.  
  - **Tabulator**: For advanced data tables.  
  - **Mermaid.js**: Likely used for documentation diagrams, though not heavily in app logic.

### AI Integration
A significant portion of the codebase (`ai/` directory) is dedicated to an AI assistant that can:

- Generate system data.
- Answer questions about the current view.
- Execute “actions” that modify the data model.

---

## Core Data Model (`currentSystemData`)

The entire application state revolves around a single global object, `currentSystemData`.  
This is the source of truth for all views. It contains:

- **teams**: Array of team objects (`id`, `name`, engineers list, capacity config).  
- **services**: Array of services (`id`, owner team, dependencies, APIs).  
- **yearlyInitiatives**: Array of initiatives (projects) with assignments (**SDE-Year (Software Development Engineer-Year)** per team), status, and **ROI (Return on Investment)**.  
- **allKnownEngineers**: A global roster of engineers, their levels, and skills.  
- **capacityConfiguration**: Settings for holidays, leave types, and global constraints.  
- **seniorManagers**, **sdms**, **pmts**: Hierarchical leadership data.

---

## Key Modules & Files

### Entry Point
- `index.html` loads all scripts.  
- `js/main.js` handles:
  - initialization  
  - routing (`switchView`)  
  - global event listeners  

### Data Management
- `js/data.js` and `js/utils.js` provide helpers.  
- `js/editSystem.js` contains the logic for **CRUD (Create, Read, Update, Delete)** forms to modify system data.

### Views
- `js/yearPlanning.js`:  
  - Implements the “Year Plan” view.  
  - Calculates **ATL (Above The Line)** vs **BTL (Below The Line)** capacity based on team constraints.  
- `js/roadmap.js` & `js/roadmapTableView.js`:  
  - Manages the initiative roadmap (quarterly / 3-year views).  
- `js/orgView.js`:  
  - Renders the org chart using D3 tree layouts and list views.  
- `js/visualizations.js`:  
  - D3 force-directed graphs for system architecture (services/dependencies).  
- `js/dashboard.js`:  
  - The executive dashboard with charts and widgets.  
- `js/capacityTuning.js`:  
  - UI for configuring team capacity (leave, overhead).

---

## AI Subsystem (`ai/`)

- `aiService.js`: Handles API calls to **LLMs (Large Language Models)** (Gemini).  
- `aiAgentController.js`:  
  - Manages the chat session.  
  - Performs context scraping (gets data from the active view).  
  - Runs the agent loop.  
- `aiAgentToolset.js`:  
  - Defines tools (functions) the AI can call to modify the system (e.g., `addInitiative`).  
- `aiPlanOptimizationAgent.js`:  
  - Specialized agent for optimizing the year plan.

---

## Relationships & Flow

### Navigation
- `main.js` manages the top bar and switches visibility of different `div` containers in `index.html`.

### Data Flow
- Views read from `currentSystemData`.  
- When a user edits (via `editSystem.js`):
  1. `currentSystemData` is updated.  
  2. The new state is saved to `localStorage`.  
  3. Views must be re-rendered to reflect changes.

### AI Flow
1. The AI controller scrapes the current view’s data to build context.  
2. The LLM returns structured JSON commands.  
3. `aiAgentToolset.js` executes those commands against `currentSystemData`.

---

## Code Quality & Style

- **Global State**: Heavy reliance on globals (`currentSystemData`, `currentViewId`).  
- **DOM Manipulation**: Direct DOM manipulation (`document.getElementById`, `innerHTML`).  
- **Modularity**:  
  - Code is split into logical files.  
  - Dependencies are implicit (global scope) rather than explicit ES imports.  

This is a sophisticated prototype/tool that mimics a full-stack application’s complexity entirely within a client-side environment.
