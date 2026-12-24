# Neural Network Fundamentals & TinyML Roadmap: From MLP/Backprop to Lightweight ECG Models

Inspired by recent educational demonstrations of multilayer sigmoid networks learning non-linear tasks (such as majority and XOR) via backpropagation, this document summarizes the foundational concepts and their roadmap relevance to BioSignal's TinyML evolution.

## 1. Core Mathematical Foundations
A standard artificial neuron computes a weighted sum followed by a non-linear activation:
\[
z = \sum_i w_i x_i + b, \qquad a = \sigma(z) = \frac{1}{1 + e^{-z}}
\]
In a multilayer perceptron (MLP), forward propagation can be expressed in matrix-vector form:
\[
Z^{(l)} = W^{(l)} a^{(l-1)} + b^{(l)}, \qquad a^{(l)} = \sigma(Z^{(l)})
\]
During training, backpropagation propagates error signals backward through the network:
\[
\delta^{(l)} = \left(W^{(l+1)}\right)^T \delta^{(l+1)} \odot \sigma'\left(Z^{(l)}\right)
\]
and updates parameters according to the gradient:
\[
\frac{\partial L}{\partial W^{(l)}} = \delta^{(l)} \left(a^{(l-1)}\right)^T
\]

## 2. Why Hidden Layers Matter: Non-Linear Separation
Tasks such as XOR and majority voting are not linearly separable and cannot be solved by a single linear layer. Hidden layers transform inputs into non-linear feature representations, enabling the network to solve complex classification and pattern-recognition tasks.

## 3. Relevance to BioSignal's TinyML Architecture
- **Current Baseline:** Random Forest with engineered time/frequency features (e.g., wavelet statistics).
- **Future Direction:** Lightweight MLPs or 1D Convolutional Neural Networks (1D-CNNs) capable of learning QRS morphology and multi-modal patterns directly from ECG/context windows.
- **Training vs. Inference Separation:**
  - Backpropagation is performed offline on a host machine during training.
  - On-device inference on STM32 uses only the forward pass, optimized via INT8 quantization and efficient activations (e.g., ReLU or piecewise approximations rather than full-precision sigmoid).
- **Noise Robustness & Context Fusion:** Deeper feature hierarchies can combine ECG, accelerometer context, and signal quality indices to reduce motion-induced false alerts.

## 4. Practical Considerations for Wearable Deployment
- Model depth and width must respect Flash/RAM limits (e.g., STM32F4 class: 1 MB Flash, 192 KB RAM).
- Quantization-aware training and fixed-point arithmetic are essential for low-power inference.
- Explainable AI (XAI) and signal quality gating remain critical when moving from tree-based models to neural networks.

## 5. Conclusion
Understanding multilayer representation learning and backpropagation provides the theoretical bridge between BioSignal's current Random Forest TinyML baseline and future lightweight neural networks for edge cardiac monitoring.
