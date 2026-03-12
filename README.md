# LangGraph Workflows Examples

This repository contains simple examples of different **LangGraph workflows** built using Python.
The goal of this project is to understand how **LangGraph structures AI workflows using graphs instead of simple chains**.

Each folder demonstrates a different **type of workflow pattern used in AI agent systems.**

---

## 📂 Project Structure

```
Langgraph_Workflow/
│
├── 1-Sequential_Langgraph_BMI
│   └── Example of sequential workflow using LangGraph
│
├── 2-Parallel_workflow_Langgraph
│   └── Example of parallel execution of nodes
│
├── 3-Conditional_workflow_Langgraph
│   └── Example of decision-based routing in LangGraph
│
├── 4-iterative_workflow_Langgraph.ipynb
│   └── Example of iterative workflow using loops
│
└── .gitignore
```

---

# 🚀 Workflows Implemented

## 1️⃣ Sequential Workflow

In this workflow, tasks execute **one after another in a fixed order**.

Example:

```
Input → Process Step 1 → Process Step 2 → Output
```

In this project, a **BMI calculator example** is used to demonstrate the sequential flow.

---

## 2️⃣ Parallel Workflow

In a parallel workflow, **multiple tasks run at the same time** and their results are combined later.

Example:

```
           → Task A →
Input →                   → Combine Results → Output
           → Task B →
```

This helps improve **efficiency and speed** when tasks are independent.

---

## 3️⃣ Conditional Workflow

Conditional workflows allow **dynamic routing** based on conditions.

Example:

```
Input → Check Condition
            ↓
       Yes / No Branch
```

Different nodes execute depending on the decision.

---

## 4️⃣ Iterative Workflow

Iterative workflows **repeat a process until a condition is satisfied**.

Example:

```
Start → Process → Check Condition → Repeat until done
```

This is useful for **refinement loops, reasoning loops, or agent feedback cycles**.

---

# 🛠 Technologies Used

* Python
* LangGraph
* LangChain
* Jupyter Notebook

---

