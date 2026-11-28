
# Micrograd

A minimal implementation of an automatic differentiation engine and a neural network built from scratch using Python.

This project explores the fundamentals of how neural networks work internally, including computational graphs, backpropagation, gradients, and gradient descent.

## Overview

Micrograd is a small educational implementation of a scalar-valued autograd engine.

Every mathematical operation creates a computational graph that tracks how values depend on one another. Using reverse-mode automatic differentiation, the engine calculates gradients through backpropagation.

On top of the autograd engine, this project implements a simple Multi-Layer Perceptron (MLP) capable of learning from a small dataset.

## Features

- **Automatic Differentiation:** Computes gradients automatically using reverse-mode autodiff.
- **Computational Graphs:** Tracks mathematical operations and their dependencies.
- **Backpropagation:** Implements backward gradient propagation using a topological ordering of the graph.
- **Mathematical Operations:** Supports addition, multiplication, subtraction, negation, and exponentiation.
- **Activation Function:** Implements the hyperbolic tangent (tanh).
- **Neural Network:** Implements Neurons, Layers, and a Multi-Layer Perceptron.
- **Gradient Descent:** Trains the network by updating weights and biases using calculated gradients.

## Architecture

The implementation consists of four main components:

1. **Value:** The fundamental data structure. Stores scalar values, gradients, and computational graph relationships.
2. **Neuron:** Contains learnable weights and a bias, followed by a tanh activation function.
3. **Layer:** Groups multiple neurons into a single layer.
4. **MLP:** Combines multiple layers to create a feedforward neural network.

## Project Structure

```text
micrograd/
│
├── micrograd.ipynb    # Implementation and experiments
├── README.md          # Project documentation
└── .gitignore         # Git ignore rules (optional)
