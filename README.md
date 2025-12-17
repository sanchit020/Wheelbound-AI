# Wheelbound AI  
### Accelerating Drug Repurposing using Agentic AI and Evolutionary Computation

## Overview
Wheelbound AI is a **Python-based conceptual prototype** developed for **EY Techathon 6.0 (Round 2)**.  
The project demonstrates how **Agentic AI** combined with **Evolutionary Computation** can accelerate the discovery of **new therapeutic indications for existing drugs**, significantly reducing manual literature review effort in pharmaceutical R&D.

This repository contains a **working Kaggle notebook prototype** that simulates the end-to-end workflow, from user input to ranked drug–disease recommendations.

---

## Problem Statement
Pharmaceutical companies typically spend **2–3 months** manually reviewing scientific literature to identify new uses for approved drugs.  
This process is:
- Time-consuming  
- Resource-intensive  
- Prone to missing non-obvious repurposing opportunities  

Data is scattered across journals, clinical trial databases, patents, and regulatory sources, making early-stage discovery inefficient.

---

## Proposed Solution
Wheelbound AI introduces a **multi-agent architecture** where:

- A **Master Agent** orchestrates the workflow  
- **Worker Agents** simulate data collection from:
  - Scientific literature  
  - Clinical trials  
  - Market and regulatory sources  
- An **Evolutionary Computation module**:
  - Generates drug–disease combinations  
  - Assigns fitness scores  
  - Evolves and ranks the most promising candidates  

The system outputs a **ranked list of potential repurposing opportunities** along with visual insights.

---

## Prototype Scope
This project is a **conceptual working model** intended to demonstrate:
- System architecture
- Agent-based workflow
- Evolutionary ranking logic
- Explainable and visual outputs

> ⚠️ Note:  
> The prototype uses **simulated data and scoring** for demonstration purposes.  
> It does not claim medical or clinical validity.

---

## System Architecture (High-Level)
1. User inputs an existing drug name  
2. Master Agent interprets the request  
3. Worker Agents generate possible disease indications  
4. Evolutionary Computation module evaluates fitness scores  
5. Results are ranked and visualized for decision support  

---

## Technology Stack
- **Language:** Python  
- **Environment:** Kaggle Notebook  
- **Libraries:**
  - pandas
  - matplotlib
  - random

---

## Repository Contents
- `wheelbound_ai_drug_repurposing.ipynb`  
  → Main working prototype notebook  
- `README.md`  
  → Project documentation  

---

## Demonstration
A **screen-recorded demo video (.mp4)** showcasing:
- Notebook execution  
- Agentic workflow  
- Evolutionary ranking  
- Output visualization  

was submitted **separately** as part of the EY Techathon Round 2 submission.

---

## Impact
- Reduces discovery time from **months to minutes**
- Improves early-stage R&D efficiency
- Helps identify non-obvious drug repurposing opportunities
- Demonstrates scalable AI-driven decision support

---

## Future Enhancements
- Integration with real biomedical databases (PubMed, ClinicalTrials.gov)
- Reinforcement learning for adaptive fitness scoring
- Toxicity and side-effect prediction modules
- Enterprise-scale deployment for pharma R&D teams

---

## Disclaimer
This project is developed **solely for academic and hackathon demonstration purposes**.  
It is **not intended for real-world clinical decision-making**.

---

## Author
**Sanchit Saini**  
EY Techathon 6.0 Participant  

