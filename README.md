# 🛡️ Wumpus World: Resolution Refutation AI

An advanced, browser-based **Knowledge-Based Agent** that navigates the classic Wumpus World environment using formal **Propositional Logic**. This project demonstrates the implementation of an automated **Inference Engine** that deduces hidden hazards through **Resolution Refutation**.

## 🚀 Live Demo
**https://wumpus-world-knowledge-based-agent-six.vercel.app/**

---

## 🧠 Technical Overview

This project goes beyond simple pathfinding by implementing a cognitive AI agent. The agent does not move randomly; it maintains a **Knowledge Base (KB)** of everything it has sensed and uses logical proofs to decide its next move.

### 1. The Inference Engine
The "brain" of the agent is built on **Propositional Logic**:
* **TELL:** Every time the agent perceives a *Breeze* or *Stench*, it tells the KB new rules in **Conjunctive Normal Form (CNF)**.
* **ASK:** Before moving to an unvisited cell, the agent asks the KB: *"Is it safe?"*
* **Resolution Refutation:** The agent uses an automated loop to resolve clauses, looking for a **null clause `{}` (contradiction)** to prove that a hazard cannot exist in a specific cell.

### 2. Environment Features
* **Dynamic Grid Sizing:** Supports custom $N \times M$ grid dimensions.
* **Randomized Hazards:** Pits, the Wumpus, and Gold are placed randomly at the start of every episode.
* **Dynamic Percepts:** Accurate generation of *Breeze* and *Stench* based on adjacency to hazards.

---

## 🎨 Professional UI & Metrics

The interface is designed with a **Glassmorphism** aesthetic, providing a modern look while maintaining high functional visibility:

* **AI Inference Engine Dashboard:**
    * **Inference Steps:** Tracks the total number of resolutions performed.
    * **Live CNF Display:** A real-time terminal window showing the active clauses inside the agent's Knowledge Base.
    * **Real-Time Percepts:** Displays the current sensations at the agent's location.
* **Visual Grid:**
    * **Gray Cells:** Unvisited/Unknown territory (Fog of War).
    * **Green Cells:** Visited and Safe.
    * **Emoji Indicators:** 🤖 (Agent), 💰 (Gold), 👹 (Wumpus), 🕳️ (Pit).

---

## 🛠️ Technology Stack
* **Logic & Backend:** Python 3.x
* **Frontend:** HTML5, CSS3 (Advanced Gradients & Backdrop Filters)
* **Integration:** [PyScript](https://pyscript.net/) (Allows Python logic to run natively in the browser without a backend server).

---

## 📂 Installation & Usage

Since this project uses PyScript, there are no heavy dependencies or environments to set up.

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/areeba-ahsan/Wumpus_World_Knowledge_Based_Agent.git](https://github.com/areeba-ahsan/Wumpus_World_Knowledge_Based_Agent.git)