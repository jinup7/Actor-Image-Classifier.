# 🎭 Actor Image Classifier (Mammootty vs Mohanlal)

This project is a **Convolutional Neural Network (CNN)** built with **TensorFlow/Keras** that classifies images of the two legendary Malayalam actors — **Mammootty** and **Mohanlal**.  

The model was trained on a custom dataset and achieves reliable accuracy in distinguishing between the two actors.

---

## 📂 Project Structure
```
Actor-Image-Classifier/
│── notebooks/
│   └── actors.ipynb        # Main Jupyter Notebook (training & testing)
│── src/
│   ├── data_preprocessing.py # Image loading & preprocessing
│   ├── train_model.py        # CNN training script
│   └── evaluate.py           # Evaluation metrics & visualization
│── models/
│   └── actor_classifier.h5   # Saved trained model
│── data/
│   └── dataset/              # Actor images (organized by class folders)
│── README.md                 # Project documentation
```

---

## 📊 Dataset
The dataset consists of images of **Mammootty** and **Mohanlal**, organized in separate folders.  

- **Structure:**
  ```
  dataset/
  │── mammootty/
  │   ├── img1.jpg
  │   ├── img2.jpg
  │   └── ...
  │── mohanlal/
      ├── img1.jpg
      ├── img2.jpg
      └── ...
  ```

- **Sample Images:**

### Mohanlal  
![Mohanlal](mohanlal.png)

### Mammootty  
![Mammootty](mammooty.png)

---

## ⚙️ Installation
Clone the repo:
```bash
git clone https://github.com/yourusername/Actor-Image-Classifier.git
cd Actor-Image-Classifier
```

Install dependencies:
```bash
pip install -r requirements.txt
```

---

## 🚀 Usage
### 1️⃣ Train the Model
```bash
python src/train_model.py
```

### 2️⃣ Evaluate the Model
```bash
python src/evaluate.py
```

### 3️⃣ Run Notebook
Alternatively, you can open and run the Jupyter notebook:
```bash
jupyter notebook notebooks/actors.ipynb
```

---

## 🧠 Model Architecture
The CNN is built using **TensorFlow/Keras** with the following layers:
- Conv2D + MaxPooling  
- Conv2D + MaxPooling  
- Flatten  
- Dense (hidden layer)  
- Dense (output layer with softmax)  

Loss: `SparseCategoricalCrossentropy`  
Optimizer: `Adam`

---

## 📈 Results
- Accuracy: ~XX% (replace with your final result)  
- Example output:

| Actor      | Prediction |
|------------|------------|
| Mammootty  | ✅ Correct |
| Mohanlal   | ✅ Correct |

(Add confusion matrix and training curves here.)

---

## 🔮 Future Improvements
- Add more actors for multi-class classification.  
- Use **transfer learning** with pretrained models (ResNet, VGG16).  
- Add a **web app** interface using Streamlit or Flask.  

---

## 🤝 Contributing
Pull requests are welcome. For major changes, please open an issue first to discuss what you’d like to change.  

---

## 📜 License
This project is licensed under the **MIT License**.
