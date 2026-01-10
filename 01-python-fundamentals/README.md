# Adhvan — Section 01: Python Fundamentals

“Before mastering intelligence, master the instrument of thought.”

— Adhvan Principle I

---

## 🧠 Overview

This section marks the foundation of the Adhvan journey — understanding Python not as a programming language, but as a **reasoning tool** for Machine Learning and System Design.

Here, we learn to think vectorially, write modularly, and build clean, composable abstractions that mirror the structure of complex ML systems.

Every topic blends **concept → math → code → reflection**, forming the habit of clarity and depth.

## 🗂 Folder Structure

01-python-fundamentals/ ├── notebooks/ │ ├── 01a_core_python.ipynb │ ├── 01b_iterators_generators.ipynb │ ├── 01c_numpy_vectorization.ipynb │ ├── 01d_oop_for_ml.ipynb │ ├── 01e_functional_patterns.ipynb │ ├── 01f_modular_code_design.ipynb │ └── 01g_practice_exercises.ipynb ├── notes/ │ ├── 01a_core_python.md │ ├── 01b_iterators_generators.md │ ├── 01c_numpy_vectorization.md │ ├── 01d_oop_for_ml.md │ ├── 01e_functional_patterns.md │ ├── 01f_modular_code_design.md │ └── 01g_summary_and_references.md ├── README.md └── requirements.txt

Each notebook explores a complete topic with:

- 🔹 Concept explanation
- 🔹 Annotated examples
- 🔹 Insights connecting Python to ML reasoning
- 🔹 References for deeper study

## 🎯 Objective

To build a strong, intuitive grasp of Python’s inner mechanics and coding philosophy for ML systems.

We aim to:

- Write vectorized, high-performance code.
- Understand iterators, generators, and lazy evaluation for efficient data handling.
- Use OOP and functional paradigms to design ML-like architectures.
- Develop modular, reusable utilities to support later Adhvan sections.

> **Think in abstractions, not syntax — because reasoning precedes implementation.**

## 🧩 Submodules

| Module                              | Focus                                                                    | Keywords                                       |
| :---------------------------------- | :----------------------------------------------------------------------- | :--------------------------------------------- |
| **01a — Core Python for Reasoning** | Understand Python’s execution model, mutability, references, and idioms. | Namespaces, list/dict, aliasing, EAFP, slicing |
| **01b — Iterators & Generators**    | Learn lazy evaluation and memory-efficient iteration.                    | `__iter__`, `__next__`, `yield`, `itertools`   |
| **01c — NumPy & Vectorization**     | Develop array-oriented reasoning central to ML.                          | Broadcasting, `einsum`, random seeding         |
| **01d — OOP for ML Systems**        | Encapsulate learning algorithms with structure.                          | Classes, inheritance, composition, `__call__`  |
| **01e — Functional Patterns**       | Write pure, composable, side-effect-free code.                           | `map`, `filter`, decorators, closures          |
| **01f — Modular Design**            | Organize reusable code and utilities for scalability.                    | `__init__.py`, imports, type hints, docstrings |
| **01g — Practice & Integration**    | Reinforce mastery with small modular ML utilities.                       | Generators, normalization, data pipeline       |

## 🔬 What You’ll Learn

- How Python thinks — namespaces, references, and memory models
- The difference between looping and vectorization
- How OOP patterns shape ML models (like PyTorch’s design)
- How functional purity and modularity improve reproducibility
- Writing code that is elegant, explainable, and reusable

## ⚙️ Environment Setup

Activate your Adhvan environment before running notebooks:

```bash
conda activate adhvan
cd C:\Users\arjit\Desktop\Adhvan\01-python-fundamentals
```

## Install any missing dependencies:

pip install -r requirements.txt

Example contents of requirements.txt:

numpy
pandas
matplotlib
tqdm
jupyter

## 🧾 Workflow Philosophy

Every notebook and note file follows the Adhvan Loop:

Concept → understand the principle deeply

Math → connect reasoning to abstraction

Code → implement, test, reflect

Notes → write insights, not summaries

References → link to authoritative, primary sources

This loop repeats in every section — from Python to Distributed Systems.

## 📚 References

Python Official Documentation

Fluent Python (2nd Ed.) — Luciano Ramalho

Effective Python — Brett Slatkin

Stanford CS231n Python/Numpy Tutorial

MIT OpenCourseWare — Introduction to Computer Science in Python

PyCon Talks by David Beazley — Generators: The Final Frontier
