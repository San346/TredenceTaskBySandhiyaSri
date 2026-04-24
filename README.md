# 🧠 Self-Pruning Neural Network

## 🔹 Approach
This project implements a self-pruning neural network where each weight is associated with a learnable gate. The gate values are passed through a sigmoid function and multiplied with the weights, allowing the model to dynamically suppress unimportant connections during training.

## 🔹 Why L1 Regularization Encourages Sparsity
Loss = Classification Loss + λ × Sparsity Loss

The sparsity loss is computed as the sum (or mean) of gate values. Since gates lie between 0 and 1, minimizing this term pushes many gates toward zero, effectively pruning corresponding weights.

## 🔹 Results

| Lambda | Accuracy | Sparsity |
|--------|---------|---------|
| 1e-5   | XX%     | XX%     |
| 1e-4   | XX%     | XX%     |
| 1e-3   | XX%     | XX%     |

## 🔹 Observations
- Increasing λ increases sparsity but reduces accuracy.
- Lower λ preserves accuracy but reduces pruning.

## 🔹 Gate Distribution

![Gate Distribution](gate_distribution.png)

## 🔹 Conclusion
The model successfully integrates pruning into training. A balance between sparsity and accuracy is required for optimal performance.