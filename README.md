# 🧱 Architecture Deep Dive – LangGraph Multi-Agent Swarm

 “I designed a supervisor-based multi-agent system using LangGraph where each agent owns a specific set of tools and responsibilities. The supervisor orchestrates them using an LLM-based routing policy, enabling grounded research plus code-driven analysis in a single conversational flow.”

This document explains the internal architecture of the **LangGraph Multi-Agent Swarm** project in detail.  
It is meant to support **interview discussions**, **code reviews**, and **future extensions**.

---

## 1. High-Level Overview

At a high level, the system is a **Supervisor–Worker multi-agent architecture** built on **LangGraph**:

- A **Supervisor LLM** (graph-level controller) decides **which agent** should act next.
- Each **specialized agent** has its **own tools and responsibilities**:
  - 🕵️ **Research Agent** → external knowledge (Wikipedia, stock CSV)
  - 📊 **Analyst Agent** → computations and charts (Python REPL)
- LangGraph manages the **graph execution**, **state passing**, and optional **streaming**.

### 1.1 Context Diagram

```mermaid
flowchart TB
    user[User] --> app[LangGraph Multi-Agent App]

    subgraph app[Supervisor + Agents System]
        S[Supervisor Node]
        R[Research Agent Node]
        A[Analyst Agent Node]
    end

    R -->|HTTP / API| wikipedia[Wikipedia Service]
    R -->|File I/O| stockcsv[Local Stock CSV File]
    A -->|Local Execution| pyrepl[Python REPL Runtime]
```

---

## 2. Core Components

### 2.1 Supervisor

**File:** `superviser.py`  

Responsibilities:

- Construct the **LangGraph**:
  - Registers **nodes** for each agent.
  - Registers the **supervisor node**.
- Provides a **routing policy** so the supervisor can decide:
  - Which node (agent) acts next
  - When the conversation is **finished**
- Orchestrates end-to-end execution:
  - Accepts user input
  - Streams intermediate messages
  - Prints or returns the final answer

Conceptually, the supervisor behaves like a **manager** who:
- Reads the user's query and current graph state
- Chooses an agent based on intent (research vs analysis)
- Waits for the agent’s result
- Optionally delegates to another agent
- Returns a synthesized final answer

### 2.2 Agents

**File:** `agent.py`  

Agents are constructed using something like `create_react_agent` from LangChain/LangGraph.  
Each agent is a **node** in the graph with:

- An underlying **LLM** (e.g., `ChatOpenAI`)
- A dedicated set of **tools**
- A simple **“reason + act + observe”** loop

#### 2.2.1 Research Agent

- Tools:
  - `wikipedia_tool`
  - `stock_data_tool`
- Behavior:
  - Interprets user query
  - Calls external tools to obtain **grounded factual data**
  - Returns **clean, summarized content** back to the supervisor

#### 2.2.2 Analyst Agent

- Tools:
  - `python_repl_tool`
- Behavior:
  - Receives instructions like: *“Use Python to compute XYZ or plot ABC”*
  - Writes Python code snippets
  - Executes them through the REPL tool
  - Returns numerical outputs or information about generated charts

> **Design Principle:** Keep **I/O tools** (Wikipedia, CSV) with the **Research Agent**, and **compute-heavy logic** with the **Analyst Agent**. This separation reduces complexity and improves explainability.

### 2.3 Tools

**Directory:** `tools/`  

Each tool is a **thin wrapper** around a specific capability.  
They are intentionally kept simple and **pure**, without business logic.

- `wikipedia_tool.py`  
  - Performs a search query
  - Fetches summary text
  - Returns concise content to be consumed by LLM

- `stock_data_tool.py`  
  - Loads stock data from a **local CSV file**
  - Filters by symbol / date range / N recent days
  - Returns a table-like structure or markdown

- `python_repl_tool.py`  
  - Safely executes Python snippets
  - Meant for **numerical analysis** and **visualization**
  - Returns text output; charts are created via `matplotlib`

### 2.4 Utilities

**Directory:** `utils/`  

- `print_util.py`  
  - Helper to pretty-print messages when streaming from LangGraph
  - Used in demos and debugging to visualize **who said what**

---

## 3. LangGraph Design

### 3.1 Graph Nodes

Conceptually, the graph includes at least these nodes:

- `supervisor` → routing & final answer synthesis
- `research_agent` → Wikipedia + stock data
- `analyst_agent` → Python REPL

Each node:

- Accepts a **shared state** (messages + metadata)
- Appends its **own outputs** (tool invocations, replies)
- Returns a **new state** to the graph runtime

### 3.2 Routing Logic
 
 
The **Supervisor node** contains logic like:

- If the query requires **external facts / stock data** → send to `research_agent`
- If the query mentions **“calculate”, “plot”, “graph”, “analyze”** → send to `analyst_agent`
- If both are needed, the supervisor can:
  - First call `research_agent`
  - Then send enriched state to `analyst_agent`
  - Finally produce a combined answer

This decision process is implemented as an **LLM-powered policy**, sometimes using a system prompt that describes each agent’s role and available tools.

---

## 4. Detailed Sequence – Example Query

Let’s walk through a realistic example:

> “Explain Tesla’s stock performance for the last 10 days and plot a chart.”

### 4.1 Sequence Diagram

```mermaid
sequenceDiagram
    participant U as User
    participant S as Supervisor
    participant R as Research Agent
    participant A as Analyst Agent
    participant ST as Stock Tool
    participant P as Python REPL

    U->>S: "Explain Tesla stock performance for last 10 days"
    S->>R: Determine needs stock data → delegate to Research Agent
    R->>ST: Request last 10 days of Tesla stock data
    ST-->>R: Returns price table
    R-->>S: Summary + structured data

    S->>A: Ask for analysis and plot
    A->>P: Execute Python to analyze & plot prices
    P-->>A: Outputs summary + chart (file / backend)

    A-->>S: Returns explanation of analysis
    S-->>U: Combined narrative + reference to chart
```

---

## 5. Data Flow

### 5.1 Data Types

- **Messages**:  
  - Role: `user`, `assistant`, `tool`
  - Content: text / structured JSON
- **Tool Inputs**:
  - e.g., `{ "symbol": "TSLA", "num_days": 10 }`
- **Tool Outputs**:
  - Tables (list of dicts / DataFrame-like)
  - Raw text summaries
  - Code execution logs

### 5.2 State Propagation

Each node **reads** from and **writes to** a shared state object, for example:

- `messages`: list of conversational turns
- `tool_results`: optional structured payloads
- `metadata`: maybe includes routing hints, flags, etc.

LangGraph manages this state per run (and can optionally store checkpoints).

---

## 6. Error Handling & Guardrails

Some recommended (and easy to add) patterns:

- **Tool-level validation**  
  - In `stock_data_tool`, validate `num_days` is within allowed range.
  - Handle missing CSV or symbol not found.
- **REPL safety**  
  - Restrict imports and built-ins.
  - Enforce timeouts and memory limitations.
- **Supervisor fallbacks**  
  - If an agent/tool fails, the supervisor can:
    - Retry with modified instructions
    - Explain the failure gracefully to the user

---

## 7. Extensibility

The architecture is designed to be **plug-and-play**:

### 7.1 Adding a New Agent

Example: a **“Report Writer” agent**

1. Create a new agent in `agent.py` with a dedicated prompt & tools.
2. Register it as a node in `superviser.py`.
3. Update the **supervisor routing prompt** to include:
   - When this new agent should be invoked
   - What format it should return results in

### 7.2 Adding New Tools

Example: a **RAG Tool** that queries a vector store

- Implement small tool in `tools/rag_tool.py`
- Attach it to an appropriate agent (e.g., Research Agent)
- Update the system prompt so the agent knows **when and how** to call it.

---

## 8. Non-Functional Considerations

- **Observability**:  
  - Use `print_util` or logging to track each node’s messages.
  - (Future) Add tracing (e.g., LangSmith or OpenTelemetry).

- **Performance**:  
  - Minimize unnecessary calls (e.g., don’t call both agents if only one is needed).
  - Cache expensive tool results when possible.

- **Maintainability**:  
  - Keep prompts, tools, and agents modular.
  - Avoid mixing business logic inside tools — keep them reusable utilities.

---

## 9. Local Development & Testing

- Run the supervisor with various example prompts:
  - Research-only: “Who is the CEO of Apple?"
  - Research + analysis: “Compare Apple and Tesla stock performance over the last 5 days.”
- Log / print each chunk from `supervisor.stream()` to verify that:
  - The **right agent** is selected.
  - Tools are invoked correctly.
  - The final response feels coherent and grounded.

---