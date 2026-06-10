# MLARM-Meta-Learning-Adaptive-Reward-Mixing-for-Traffic-Signal-Control
AI-powered traffic signal optimization using Multi-Agent Reinforcement Learning, DQN agents, and adaptive meta-learning based reward mixing in SUMO.
MLARM (Meta-Learning Adaptive Reward Mixing) is a Multi-Agent Reinforcement Learning (MARL) framework designed to optimize urban traffic signal control in dynamic smart-city environments.

Traditional traffic signal systems rely on fixed timing schedules and cannot adapt to changing traffic conditions, leading to increased congestion and vehicle delays. While existing MARL-based approaches improve adaptability, they typically use fixed reward configurations that cannot respond to varying traffic patterns.

To address this limitation, MLARM introduces an adaptive reward mixing mechanism powered by a meta-learning based α-Network. The α-Network dynamically determines the optimal balance between local intersection rewards and global network rewards based on real-time traffic conditions. This enables traffic signal agents to coordinate more effectively while maintaining decentralized decision-making.

## Key Features

* Multi-Agent Reinforcement Learning (MARL) framework for traffic signal optimization.
* Four Deep Q-Network (DQN) agents controlling independent intersections.
* Meta-learning based α-Network for adaptive reward mixing.
* Real-time traffic simulation using SUMO and TraCI.
* Dynamic adaptation to normal and peak-hour traffic conditions.
* Bi-level optimization framework for joint policy and reward learning.

## Tech Stack

* Python
* PyTorch
* SUMO (Simulation of Urban Mobility)
* TraCI API
* Deep Q-Network (DQN)
* Multi-Agent Reinforcement Learning (MARL)
* NumPy
* Matplotlib

## Results

MLARM was evaluated on a 2×2 traffic network under varying traffic conditions ranging from 400 to 800 vehicles per hour.

Performance highlights:

* 27.3% lower average waiting time compared to the best fixed-reward MARL baseline.
* 56.8% improvement over traditional fixed-time traffic signal systems.
* Improved network-wide traffic coordination through adaptive reward optimization.
* Stable convergence of the meta-learning α-Network with minimal computational overhead.

## Future Improvements

* Scaling to larger urban traffic networks.
* Integration with real-world traffic datasets.
* Real-time deployment using IoT-enabled traffic infrastructure.
* Adaptive reward updates at every simulation step instead of episode-level updates.

This project demonstrates how meta-learning can enhance Multi-Agent Reinforcement Learning systems by dynamically adapting reward structures, resulting in more efficient and scalable traffic management solutions for smart cities.

