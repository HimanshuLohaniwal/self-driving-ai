# self-driving-ai

A beginner project: a neural network that learns to drive a car in a 2D simulation.

## Goal

Build a small self-driving car simulation in Python (Pygame) where a custom
neural network learns to drive by trial and error.

## Stack

- Python 3.14
- Pygame (simulation / rendering)
- NumPy (numeric arrays for the neural network)
- Custom neural network implemented in pure Python/NumPy

## Project structure

```
self-driving-ai/
├── main.py                  # Entry point
├── config/
│   └── neat-config.txt      # NEAT configuration (kept for experiments)
├── simulation/
│   ├── car.py               # Car state and controls
│   ├── track.py             # Track / road definition
│   ├── physics.py           # Movement and collision updates
│   └── sensors.py           # Distance sensors (ray casting)
├── ai/
│   ├── neuron.py            # Single neuron
│   ├── neural_network.py    # Network built from neurons
│   ├── backprop.py          # Backpropagation training
│   ├── genetic_algorithm.py # Evolution-based training helpers
│   └── neat_training.py     # NEAT training experiment
├── visualization/
│   ├── renderer.py          # Drawing the simulation with Pygame
│   └── statistics.py        # Fitness / score tracking and plotting data
├── experiments/             # Saved experiment runs / notes
└── models/                  # Saved trained models
```

## Setup

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python main.py
```

## Status

Scaffolding only — simulation and AI modules are stubs to be implemented step by step.
