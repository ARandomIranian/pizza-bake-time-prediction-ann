# 🍕 Pizza Bake Time Prediction using ANN

A simple Artificial Neural Network (ANN) regression project built with TensorFlow and Keras. The model predicts the baking time of a pizza based on its diameter, cheese amount, and number of toppings.

## 📖 About

This project demonstrates how an Artificial Neural Network can be used for a regression task. Instead of predicting a class, the model predicts a continuous numerical value—the estimated bake time of a pizza.

A synthetic dataset is generated using NumPy, then the data is preprocessed, the model is trained, evaluated, and used to make predictions.

## ✨ Features

- Artificial Neural Network (ANN)
- Regression using TensorFlow/Keras
- Feature scaling with StandardScaler
- Training and validation loss visualization
- Example prediction after training

## 🛠 Technologies

- Python
- TensorFlow / Keras
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

## 📊 Input Features

The model uses the following features:

- Pizza diameter (cm)
- Cheese amount (grams)
- Number of toppings

### 🎯 Output

- Predicted pizza bake time (minutes)

## 🚀 How to Run

1. Clone the repository.

```bash
git clone https://github.com/yourusername/pizza-bake-time-ann-regression.git
```

2. Install the required libraries.

```bash
pip install tensorflow pandas numpy matplotlib scikit-learn
```

3. Open the notebook.

```bash
jupyter notebook
```

4. Run all cells.

## 📈 Example Prediction

Example input:

- Diameter: 32 cm
- Cheese: 180 g
- Toppings: 2

Output:

```
Predicted bake time: XX.XX minutes
```

(The exact prediction will vary depending on training.)

## 📂 Dataset

This project uses a synthetically generated dataset created with NumPy for educational purposes.

## Example of output:
<img width="1846" height="904" alt="outputofpizza" src="https://github.com/user-attachments/assets/4849515e-9942-4262-9465-ce14e0c5a5cc" />

