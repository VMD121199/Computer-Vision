# Level 2 — Machine Learning & Deep Learning Fundamentals

[← Back to main roadmap](../README.md) | [← Previous: Level 1](../01-foundations/README.md) | [Next: Level 3 →](../03-deep-learning-cv/README.md)

> **Status:** Conceptual roadmap — implementations for this level are not yet in the repo. Contributions welcome!

---

## 2.1 Classical Machine Learning
- [ ] Regression & classification: linear/logistic regression, SVM, k-NN, decision trees, random forests
- [ ] Model evaluation: train/val/test splits, cross-validation, confusion matrix, ROC-AUC
- **Project idea:** Handwritten digit classification using HOG features + SVM
- **In this repo:** [digit-recognizer](../03-deep-learning-cv/image-classification/digit-recognizer/README.md) includes a classical ML baseline before moving to CNNs

## 2.2 Neural Network Fundamentals
- [ ] Perceptron, MLPs, activation functions
- [ ] Backpropagation, gradient descent variants (SGD, Adam, RMSProp)
- [ ] Regularization: dropout, batch normalization, weight decay
- **Resources:** *Deep Learning Specialization* (Andrew Ng), *Dive into Deep Learning* (d2l.ai)

## 2.3 Deep Learning Frameworks
- [ ] PyTorch: tensors, autograd, `nn.Module`, training loops, `Dataset`/`DataLoader`
- [ ] TensorFlow/Keras: `tf.data`, Keras API, custom training loops
- **Project idea:** Implement the same MLP/CNN in both PyTorch and TensorFlow as a baseline comparison

> Note: all Level 3 projects in this repo currently use TensorFlow/Keras (and `ultralytics` for YOLO). A PyTorch-based project here would be a great contribution to balance both frameworks across the repo.
