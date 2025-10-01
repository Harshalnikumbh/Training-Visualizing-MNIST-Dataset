# Training & Visualizing MNIST Dataset  

This project demonstrates handwritten digit recognition using the **MNIST dataset** and a simple **Neural Network built with TensorFlow/Keras**.  
The model achieves **97% accuracy** after training for just 5 epochs.  

## 📌 Project Overview  
- Loads and preprocesses the MNIST dataset (normalization + one-hot encoding).  
- Builds a simple **Sequential model** with:  
  - Input layer → Flatten (28x28 → 784)  
  - Dense layer (128 neurons, ReLU activation)  
  - Output layer (10 neurons, Softmax activation).  
- Compiles the model with **Adam optimizer** and **categorical crossentropy loss**.  
- Trains the model for 5 epochs with a batch size of 32.  

## 🛠 Tech Stack  
- Python  
- TensorFlow / Keras  
- NumPy  

## 📊 Results  
- **Test Accuracy:** ~97%  
- Fast training with simple architecture.  
