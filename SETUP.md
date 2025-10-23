# Spinning Up Environment Setup

This repository contains the conda environment configuration for learning deep reinforcement learning with OpenAI Spinning Up.

## Prerequisites

- [Anaconda](https://www.anaconda.com/download) or [Miniconda](https://docs.conda.io/en/latest/miniconda.html) installed on your system
- Linux or macOS (Spinning Up has limited Windows support)

## Creating the Environment

Once you have conda installed, create the environment using:

```bash
conda env create -f environment.yml
```

This will create a conda environment named `spinningup` with Python 3.9 and all necessary dependencies including:
- PyTorch (deep learning framework)
- Gymnasium (modern OpenAI Gym replacement)
- OpenAI Gym (classic control and Box2D environments)
- Spinning Up (OpenAI's deep RL educational package)
- TensorBoard (for visualization)
- Jupyter (for notebooks)
- MPI4py (for parallel training)

## Activating the Environment

After creation, activate the environment with:

```bash
conda activate spinningup
```

## Verifying the Installation

Test that everything is installed correctly:

```bash
python -c "import spinup; import gymnasium; import torch; print('Setup successful!')"
```

## Resources

- [Spinning Up Documentation](https://spinningup.openai.com/)
- [Gymnasium Documentation](https://gymnasium.farama.org/)
- [PyTorch Documentation](https://pytorch.org/docs/)

## Notes

- OpenMPI may need to be installed separately on some systems: `brew install openmpi` (macOS) or `sudo apt-get install libopenmpi-dev` (Linux)
- For MuJoCo physics engine support (optional), you'll need a separate license and installation
- The Classic Control and Box2D environments in Gym are free and great for getting started
