Welcome to the Software Management & Planning Tool

The Software Management & Planning Tool is a sophisticated, client-side **SPA (Single Page Application)** designed for engineering leaders, **TPMs (Technical Program Managers)**, and architects. It bridges the gap between organizational design (**Conway's Law**) and strategic planning.

🚀 **Zero-Backend Architecture**: This tool runs entirely in your browser. All data is persisted securely in your local storage. No servers, no setup, no data leaks.

<img width="1045" height="974" alt="Screenshot 2025-11-22 at 15 02 36" src="https://github.com/user-attachments/assets/6fe21b8f-9d49-4f74-b0e1-c3d618030445" />


---

## 🌟 Key Features

### 🤖 AI-Powered Engineering Partner

Stop planning in isolation. The built-in AI Action Agent (powered by Google Gemini) understands your specific system context.

- **System Generation**: Create realistic architecture and team structures from a single text prompt (e.g., “Design a Neobank”).  
- **Plan Optimization**: Run the Optimization Agent to analyze your yearly plan and automatically suggest scope cuts to fit **ATL (Above The Line)**.  
- **Contextual Chat**: Ask questions like:
  - “Which teams are overloaded?”  
  - “Generate a risk assessment for Q3.”  

---

### 📊 Strategic Capacity Planning

Move beyond simple spreadsheets.

- **ATL/BTL Logic**: Automatically calculates which initiatives are funded (**ATL (Above The Line)**) based on real-time team capacity.  
- **Capacity Tuning**: Configure granular constraints including leave, public holidays, organizational overhead, and AI productivity gains.  
- **Drag-and-Drop**: Prioritize initiatives visually to see immediate impacts on the cut-line.  

---

### 🕸️ Architecture & Org Visualization

Visualize the reality of your software factory.

- **Force-Directed Graphs**: See how your Services, **APIs (Application Programming Interfaces)**, and Platform Dependencies interconnect.  
- **Org Charts**: Switch between Block, List, and Engineer views to analyze your hierarchy.  
- **Conway's Law Check**: Visualize relationships between Teams based on the services they own.  

---

## 📚 Documentation

Explore the detailed documentation to master the tool.

- **➤ Core Data Model & Architecture**  
  Understand the relationships between Senior Managers, **SDMs (Software Development Managers)**, Teams, Services, and Initiatives. Includes a full class diagram.  

- **➤ Getting Started Guide (Coming Soon)**  
  How to load sample data, configure your API keys, and create your first system.  

- **➤ AI Assistant & Agents (Coming Soon)**  
  A deep dive into the AI capabilities, including the Plan Optimization Agent and available slash commands.  

---

## ⚡ Quick Start

1. **Launch the App**: Open `index.html` in a modern browser.  
2. **Load a Sample**: Click **“Load System”** in the top bar and choose a preset like **StreamView (Video Streaming)** or **FinSecure (FinTech)** to explore a fully populated dataset.  
3. **Enable AI**: Click **“AI Settings”**, check **“Enable”**, and paste your free Google Gemini API key.  
4. **Explore**:  
   - Navigate to **“System Overview”** to see the architecture.  
   - Open **“Year Plan”** to start prioritizing work.  

---

## 🛠️ Tech Stack

- **Core**: Vanilla JavaScript (**ES6+ (ECMAScript 2015+)**), HTML5, CSS3.  
- **Visualization**: D3.js (Graphs/Trees), Chart.js (Dashboards).  
- **Data Grid**: Tabulator.  
- **AI**: Google Gemini API (via client-side calls).