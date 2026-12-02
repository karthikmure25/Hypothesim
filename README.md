# Hypothesim: Agentic Science

**HackPrinceton Fall 2026** · [Devpost](https://devpost.com/software/hypothesim) · [Demo video](https://www.youtube.com/watch?v=8Q37AHPOI2A) · [Live site](https://hypothesimweb-production.up.railway.app) · [Original team repo](https://github.com/alenabhilash03-beep/DolphinsHackPton)

Hypothesim turns a drug hypothesis written in plain English into cited research, interactive simulations, and views of real molecular structures, so a scientist can test "what if?" questions in minutes instead of setting up separate tools.

> *Example: "Would tripling an antibody's half-life maintain antigen binding longer than improving its binding affinity tenfold?"*

## What It Does

1. **Researches the hypothesis.** An AI agent searches the scientific literature (Europe PMC), pulls experimentally measured parameters from papers with citations, and flags anything it couldn't find, instead of making it up.
2. **Builds the experiment.** It picks the right models for the hypothesis and configures a simulation from the cited values.
3. **Simulates it.** A numerical engine computes drug concentration and target occupancy over time. The engine uses real equations, not LLM guesses.
4. **Lets you experiment live.** Users can change dosage, half-life, clearance, and binding affinity, and the plots recalculate instantly without calling the AI again.
5. **Shows the molecules.** A 3D viewer displays real antibody–antigen structures from the Protein Data Bank and highlights the binding interface.
6. **Explains the results.** The agent summarizes what the simulation shows, separates reported evidence from calculated results and assumptions, and suggests follow-up experiments.

## Architecture

```
Next.js + React frontend  ──►  FastAPI backend
                                 ├── Simulation engine (NumPy, SciPy)
                                 │     ├── Pharmacokinetics: exact one-compartment model for IV infusions and boluses
                                 │     └── Binding: mass-action antibody–antigen kinetics solved with SciPy's ODE solver
                                 ├── AI agent (LangChain + NVIDIA Nemotron, traced in LangSmith)
                                 │     └── Tools: literature search, cited parameter extraction, simulation, structure analysis
                                 ├── Research sources: Europe PMC, ChEMBL, RCSB PDB
                                 └── Visualizations served to Plotly and 3Dmol.js
```

## My Role

I co-built the **backend** with one other teammate:

- Wrote the **FastAPI** service that connects the frontend, the simulation engine, and the AI agent
- Implemented the **pharmacokinetic and binding simulations** in NumPy and SciPy, keeping linked parameters consistent so that, for example, changing affinity updates the dissociation rate
- Connected the backend to the **LangChain agent** and its research and simulation tools

- Built the **asynchronous research job system**. The AI agent can take a minute or more to search and read papers, so each research request runs as a background job with a time limit. The backend saves every progress step to SQLite and streams it live to the frontend with server-sent events. That way, users watch the agent work in real time instead of staring at a loading screen. If the connection drops, the stream picks up where it left off without losing updates.

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js, React, TypeScript, Tailwind |
| Backend | Python, FastAPI |
| Simulation | NumPy, SciPy |
| AI agent | LangChain, NVIDIA Nemotron, LangSmith |
| Visualization | Plotly.js, 3Dmol.js |
| Data sources | Europe PMC, ChEMBL, RCSB PDB |
| Deployment | Docker, Railway |

## Running It Locally

Requires Python 3.12, Node.js 22+, and [uv](https://docs.astral.sh/uv/).

```sh
uv sync --locked
npm ci
cp .env.example .env    # add your API keys
uv run python scripts/start_local.py --build
```

The simulation engine runs without any AI credentials. Full setup details are in the [original repo's README](https://github.com/alenabhilash03-beep/DolphinsHackPton).

## Team

- Alen Abhilash
- Daxing Yang
- Pratik Patel
- Karthikeya Mure

Built in 36 hours at HackPrinceton Fall 2026.
