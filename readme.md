# 🤖 LangGraph AI Agents Collection
### Smart Home Agent • Sequential Graphs • Multi-Step Workflows • LLM Integration

This repository contains multiple hands-on implementations of **LangGraph-based AI agents and workflows**, built while learning stateful LLM orchestration.

The project demonstrates:

- ✅ Stateful AI systems
- ✅ Graph-based workflow design
- ✅ Sequential and multi-stage agents
- ✅ Smart Home simulation agent
- ✅ CLI-based agent scripts
- ✅ Jupyter Notebook experiments
- ✅ Environment-aware AI logic

---

# 📌 What is LangGraph?

LangGraph is a framework for building **stateful, multi-step AI workflows** using graph structures.

Instead of simple prompt → response systems, LangGraph allows:

- Nodes (functions or LLM calls)
- Edges (flow between nodes)
- Shared State (data passed between steps)

This enables building:

- Multi-step reasoning agents
- Smart automation workflows
- Decision-based systems
- Tool-using AI agents

---

# 🗂 Repository Structure

```
langraph/
│
├── agent1.py
├── Building_simple_ai_agent_samrt_home.ipynb
├── langgraph_stage_1.ipynb
├── langgraph_stage_2.ipynb
├── langgraph_sequential.ipynb
├── langraph_with_huggingface.ipynb
├── multioperations.ipynb
│
├── requirements.txt
├── .gitignore
├── .env              (local only - not uploaded)
└── venv/             (local only - not uploaded)
```

---

# 📚 Project Components Explained

---

## 1️⃣ agent1.py

A simple CLI-based LangGraph agent demonstrating:

- Graph creation
- Node definition
- START → END flow
- State handling
- User input loop

This shows the core mechanics of LangGraph in a clean Python script.

Run with:

```bash
python agent1.py
```

---

## 2️⃣ Smart Home AI Agent (Notebook)

File:
```
Building_simple_ai_agent_samrt_home.ipynb
```

This notebook simulates a smart home environment using an `Environment` class.

### Environment State Includes:
- Time of day
- Temperature
- User presence
- Natural light level

### Features:
- Update environment state
- Retrieve environment state
- Agent reacts based on conditions

This demonstrates how **stateful systems can control decisions dynamically**.

---

## 3️⃣ LangGraph Stage 1 & Stage 2 Notebooks

Files:
- `langgraph_stage_1.ipynb`
- `langgraph_stage_2.ipynb`

These notebooks demonstrate:

- Basic graph setup
- Node definitions
- Passing state
- Multi-step workflow execution
- Gradual complexity increase

Perfect for understanding graph fundamentals.

---

## 4️⃣ Sequential Workflow Example

File:
```
langgraph_sequential.ipynb
```

Demonstrates:

- Node1 → Node2 → Node3 execution
- Sequential data transformation
- How state evolves step-by-step

This is important for understanding pipeline-style LLM workflows.

---

## 5️⃣ HuggingFace Integration

File:
```
langraph_with_huggingface.ipynb
```

Shows how to:

- Integrate external LLM models
- Combine LangGraph structure with HuggingFace models

---

## 6️⃣ Multi-Operations Example

File:
```
multioperations.ipynb
```

Demonstrates:

- Multiple node types
- Conditional flows
- Branching logic
- More complex orchestration

---

# ⚙️ Installation Guide

## 1️⃣ Clone Repository

```bash
git clone https://github.com/Subhaga2000/langraph_first_projects.git
cd langraph
```

---

## 2️⃣ Create Virtual Environment

### Windows
```bash
python -m venv venv
venv\Scripts\activate
```

### Mac/Linux
```bash
python -m venv venv
source venv/bin/activate
```

---

## 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

If `requirements.txt` is missing, create one:

```bash
pip freeze > requirements.txt
```

---

# 🔐 Environment Variables

Create a `.env` file:

```
OPENAI_API_KEY=your_key_here
```

⚠️ Never upload `.env` to GitHub.

---

# ▶️ Running the Project

### Run Python Script Agent
```bash
python agent1.py
```

### Run Jupyter Notebooks
```bash
jupyter notebook
```

Or open directly in VS Code.

---

# 🧠 Concepts Covered

This project demonstrates:

- Graph-based AI orchestration
- Stateful agent design
- Multi-step reasoning
- Sequential LLM pipelines
- Conditional flows
- Environment-based decision systems
- Integration with different model providers

---

# 🚫 What NOT to Upload

Never upload:

- `.env`
- `venv/`
- `__pycache__/`
- `.ipynb_checkpoints/`

---

# ✅ Recommended .gitignore

```gitignore
.env
venv/
.venv/
__pycache__/
*.pyc
.ipynb_checkpoints/
```

---

# 🌟 Future Improvements

- Convert notebooks into clean modular Python files
- Add tool usage to agents
- Add memory integration
- Add Streamlit UI
- Deploy as web-based AI workflow system

---

# 👨‍💻 Author

Built as part of practical learning in LangGraph-based AI workflow systems.

---

# ⭐ If You Found This Useful

Consider giving this repository a star!
