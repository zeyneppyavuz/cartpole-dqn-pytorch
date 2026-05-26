# CartPole DQN - PyTorch

Training a Deep Q-Network (DQN) agent to balance a pole on a cart using PyTorch and Gymnasium.

## Results
The agent learns to balance the pole, reaching 200+ average reward after 300 episodes.

![Training Curve](cartpole_dqn.png)

## What I learned
- Markov Decision Process (MDP)
- Q-Learning and Deep Q-Network (DQN)
- Experience Replay Buffer
- Target Network

## Setup
```bash
conda create -n rl-env python=3.10
conda activate rl-env
pip install torch gymnasium matplotlib numpy
```

## Run
Open `dqn_cartpole.ipynb` in VS Code or Jupyter.
