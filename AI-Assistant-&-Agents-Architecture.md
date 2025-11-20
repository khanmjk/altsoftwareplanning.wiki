# AI Assistant & Agents Architecture

The Software Management & Planning Tool features a native, client-side AI integration. Unlike simple chatbots, this system uses an Agentic Architecture where the AI can read the current application state ("Context Scraping") and execute code to modify data ("Tool Use").

## 🧠 Architecture Overview

The AI subsystem is composed of four distinct layers that handle communication, state management, reasoning, and execution.
graph TD
    User[User] -->|Type/Click| ChatUI[Chat UI (aiChatAssistant.js)]
    ChatUI -->|Submit| Controller[Agent Controller (aiAgentController.js)]
    
    subgraph "AI Subsystem"
        Controller -->|1. Scrape Data| ViewContext[Current View Data]
        Controller -->|2. Send History + Context| Service[AI Service (aiService.js)]
        Service -->|3. API Call| LLM[Google Gemini API]
        LLM -->|4. JSON Plan| Service
        Service -->|5. Response| Controller
        
        Controller -->|6. Parse Plan| Toolset[Agent Toolset (aiAgentToolset.js)]
        Toolset -->|7. Execute| AppLogic[App Core Logic (utils/editSystem)]
    end
    
    AppLogic -->|Update| SystemData[currentSystemData]
    SystemData -->|Refresh| ViewContext

## 🧩 Core Components

### 1. AI Service (`ai/aiService.js`)

The low-level communications layer.

* **API Management:** Handles direct calls to the Google Gemini API.
* **Resilience:** Implements exponential backoff and retry logic (`_fetchWithRetry`) to handle `429 Too Many Requests` or `503` errors common with free-tier keys.
* **System Generation:** Contains the specialized prompt engineering and JSON schema validation required to generate entire software systems from scratch.

### 2. Agent Controller (`ai/aiAgentController.js`)

The "Brain" of the assistant.

* **State Management:** Maintains the conversation history and token counts.
* **Context Scraping:** Dynamically pulls data from the active view. For example, if you are looking at the **Year Plan**, it scrapes the `planningTable` and `teamLoadSummary` objects. If you are on the **Dashboard**, it scrapes the specific widget data.
* **Plan Execution:** Parses the LLM's response. If the AI wants to take action (e.g., `<execute_plan>`), the Controller routes the command to the Toolset.

### 3. Agent Toolset (`ai/aiAgentToolset.js`)

The "Hands" of the assistant. This file defines the whitelist of allowed actions the AI can perform.

* **Capabilities:**
    * `addInitiative`, `updateInitiative`, `deleteInitiative`
    * `moveEngineerToTeam`, `addEngineerToRoster`
    * `addNewTeam`, `addNewService`
    * `reassignTeamToSdm`
* **Safety:** Acts as a sandbox. The AI cannot execute arbitrary JavaScript; it can only trigger these pre-defined functions with validated payloads.

### 4. Plan Optimization Agent (`ai/aiPlanOptimizationAgent.js`)

A "Specialist Agent" designed for a specific complex workflow.

* **Workflow:** Analyze → Propose → Confirm.
* **Logic:** It iteratively analyzes "Below The Line" (BTL) initiatives in the Year Plan. It asks the LLM to find specific, justifiable cuts to SDE estimates to fit these items "Above The Line".
* **UI Integration:** Streams progress updates ("Thinking...", "Running iteration 3/5...") directly into the chat UI.

## 🚀 Key Capabilities

### 1. System Generation

**Trigger:** "Create with AI" button on Home Screen.

* **Mechanism:** Sends a massive "System Prompt" containing the full JSON data schema (Teams, Services, Initiatives, Goals) to the LLM.
* **Prompt Engineering:** Uses a `minimalSchemaExample` to teach the LLM the exact data structure required by the application, ensuring valid JSON output that loads instantly.

### 2. Context-Aware Analysis

**Trigger:** Chat Panel (Side Bar).

* **Context:** When you ask *"Why is this team overloaded?"*, the Controller injects a snapshot of the *current screen's data* into the prompt.
* **Privacy:** Data is sent *only* to the LLM provider (Google) via your API Key. No intermediate servers are used.

### 3. Autonomous Actions

**Trigger:** Natural language requests (e.g., *"Add a new backlog item to refactor Auth"*).

* **Flow:**
    1.  LLM identifies intent.
    2.  LLM generates a JSON plan: `{ "command": "addInitiative", "payload": { "title": "Refactor Auth"... } }`.
    3.  Controller receives plan and calls `aiAgentToolset.executeTool('addInitiative', payload)`.
    4.  Application state updates and UI refreshes automatically.

---

## 🛠️ Configuration

To use the AI features, you must configure a provider in the **AI Settings** modal.

| Setting | Value | Description |
| :--- | :--- | :--- |
| **Enable AI** | `Checked` | Activates the UI elements (Chat button, Optimize button). |
| **Provider** | `Google Gemini` | Currently the only supported provider for the MVP. |
| **API Key** | `Your Key` | A valid API key from [Google AI Studio](https://aistudio.google.com/). |

> **Security Note:** The API key is stored in the browser's `localStorage`. It is never transmitted to any third-party backend, only directly to the Google Gemini API endpoint.
