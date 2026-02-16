# Fashion MNIST Classification using Neural Networks

This project focuses on classifying clothing images from the **Fashion MNIST dataset** using a Neural Network model.

Fashion MNIST is a drop-in replacement for the original MNIST dataset, but instead of handwritten digits, it contains grayscale images of clothing items.

---

## 📌 Project Objective

To build and evaluate a machine learning model that can correctly classify fashion products into one of 10 categories.

---

## 📊 Dataset Information

- 70,000 grayscale images
- 60,000 training samples
- 10,000 testing samples
- Image size: 28 × 28 pixels
- 10 classes:

| Label | Category        |
|-------|-----------------|
| 0     | T-shirt/Top     |
| 1     | Trouser         |
| 2     | Pullover        |
| 3     | Dress           |
| 4     | Coat            |
| 5     | Sandal          |
| 6     | Shirt           |
| 7     | Sneaker         |
| 8     | Bag             |
| 9     | Ankle Boot      |

---

## 🛠️ Technologies Used

- Python
- NumPy
- Matplotlib
- TensorFlow / Keras
- Jupyter Notebook

---

## 📂 Project Structure

```
MNIST-Dataset/
│── nn_project_fashion_mnist.ipynb
│── README.md
```

---

## ⚙️ Project Workflow

1. Load Fashion MNIST dataset  
2. Data normalization (pixel scaling 0–255 → 0–1)  
3. Flattening images (if using dense network)  
4. Build Neural Network model  
5. Train model on training data  
6. Evaluate performance on test data  
7. Visualize predictions and accuracy  

---

## 🧠 Model Architecture

- Input Layer (784 neurons if flattened)
- Hidden Dense Layer(s) with activation function
- Output Layer (10 neurons with Softmax)

*(Modify this section based on your actual architecture — number of layers, neurons, dropout, etc.)*

---

## 📈 Results

- Training Accuracy: 92%
- Test Accuracy: 87.5%
- Loss curve visualization included
- Prediction samples visualized


---

## 📉 Evaluation Metrics

- Accuracy
- Loss
<img width="1022" height="665" alt="image" src="https://github.com/user-attachments/assets/bb509426-2aa3-4df2-bced-26720701ac33" />


---

## 🚀 How to Run

1. Clone the repository:
```
git clone https://github.com/dhruvi003/MNIST-Dataset.git
cd MNIST-Dataset
```

2. Install required libraries:
```
pip install tensorflow numpy matplotlib
```

3. Run the notebook:
```
jupyter notebook nn_project_fashion_mnist.ipynb
```

---

## 🔍 Key Learnings

- Image preprocessing techniques
- Neural Network fundamentals
- Softmax classification
- Overfitting vs underfitting
- Model evaluation and visualization

---

## 📌 Future Improvements

- Implement Convolutional Neural Network (CNN)
- Add Dropout for regularization
- Perform hyperparameter tuning
- Deploy using Streamlit or Flask
- Save and load trained model

---

## 📜 License

This project is created for learning and educational purposes.
