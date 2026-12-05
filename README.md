
# Connect Four AI

## Project Description
This project implements a Connect Four game with Human vs Human and Human vs AI gameplay.

The AI uses the Minimax algorithm with Alpha-Beta Pruning to select the best possible move.

## Features
- 6x7 Connect Four game board
- Human vs Human mode
- Human vs AI mode
- Minimax algorithm
- Alpha-Beta Pruning
- Heuristic evaluation function
- Performance comparison of Minimax and Alpha-Beta Pruning

## Technologies Used
- Python 3.11
- NumPy
- Matplotlib
- Jupyter Notebook

## Environment Setup

Create the Conda environment:

    conda env create -f environment.yml

Activate it:

    conda activate connect_four_env

Start Jupyter Notebook:

    jupyter notebook

## Experiments
- Comparison of Minimax without pruning and Alpha-Beta Pruning at depth 5.
- Performance analysis at depths 4, 5, and 6.
