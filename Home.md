# MIDAS v23.6 Wiki: The Strategic Command Center
## 📖 1. Theoretical Foundations
The MIDAS platform is built upon the concept of Structural Integrity Modeling. Unlike traditional wargames that focus on unit counts, MIDAS measures the viability of an actor’s "Center of Gravity" (COG).

### Center of Gravity (COG) Mapping
Every scenario in MIDAS assigns a specific COG to each actor. This represents the primary domain that, if shattered, leads to systemic collapse.

National Resolve: Used in high-friction insurgencies or defensive sieges.

Economic Stability: Used in maritime blockades and trade wars.

Technological Infrastructure: Crucial for orbital and cyber-grid scenarios.

## ⚙️ 2. Operational Logic & Math
The simulation engine runs on a Systemic Decay Algorithm. Every turn, the actor's integrity is recalculated based on cumulative stress and friction.

### The Resilience Test (Black Swan Engine)
The Black Swan event is the cornerstone of MIDAS v23.6’s risk assessment. It injects a stochastic shock that allows analysts to differentiate between Endurance (lasting long under steady pressure) and Resilience (surviving a sudden, massive shock).

### The Sawtooth Attrition Pattern
In prolonged conflicts (e.g., Ukraine Attrition), MIDAS models the reliance on external supply lines. This creates a "Sawtooth" visualization, where integrity periodically spikes back up through aid moves, only to resume its decay.

## 🎮 3. User Manual (The Command Center)
The GUI is designed to be the central hub for the analyst.

Select Flashpoint: Choose one of the 10 pre-configured global scenarios.

Select AI Doctrine:

Aggressive: High risk-taking, seeks rapid knockout moves.

Cautious: Prioritizes defense and repair; survives longer in attrition.

Standard: A balanced approach.

Execute Simulation: Watch the live decay-feed in the embedded Matplotlib canvas.

Save Briefing: Export the "Root Cause Analysis" (The Why) to a timestamped file.

## 🛠️ Developer Reference: Code Architecture
For developers looking to extend MIDAS, the code follows a modular "Model-View-Controller" (MVC) pattern:

The Model: StrategicEngine and SCENARIO_INTEL (The Math & Data).

The View: FigureCanvasTkAgg and MidasIntelligenceSuite (The GUI).

The Controller: run_simulation() (The logic that binds them).
