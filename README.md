# Micrograd from Scratch

Built a scalar-valued autograd engine and trained a simple MLP from scratch, 
following Andrej Karpathy's Neural Networks: Zero to Hero - Video 1.

## What's implemented
- Value class with automatic gradient tracking
- Forward pass through add, multiply, tanh, exp, pow operations
- Backward pass with backpropagation
- Neuron, Layer, MLP classes
- Complete training loop with gradient descent

## Key concepts learned
- Computation graphs and _prev tracking
- Chain rule and local gradients
- Topological sort for correct backprop order
- Manual vs automatic backpropagation

## Reference
Andrej Karpathy's Neural Networks: Zero to Hero
https://youtube.com/playlist?list=PLAqhIrjkxbuWI23v9cThsA9GvCAUhRvKZ
