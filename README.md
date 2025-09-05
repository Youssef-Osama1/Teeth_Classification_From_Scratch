# 🦷 Teeth Classification (From Scratch - Simplified VGG16 Architecture)

## 📌 Project Overview  
This project focuses on **classifying dental images into 7 distinct categories** using deep learning.  
It covers the full pipeline from **data preprocessing** and **visualization** to **model training** and **evaluation**.  

The current version implements a **baseline CNN model inspired by a simplified VGG16-like architecture** trained **from scratch**.  
The goal is to later improve performance using **transfer learning** with pretrained models.  

---

## ⚙️ Steps Implemented  

### 1. Data Preprocessing  
- Used **ImageDataGenerator** for rescaling and data augmentation:  
  - Rotation, zoom, width/height shift, and horizontal flip.  
- Split dataset into **training (80%)**, **validation (10%)**, and **test (10%)**.  

### 2. Data Visualization  
- Visualized **class distribution** (bar plot).  
- Displayed **augmented images** to verify transformations.  

### 3. Model Training  
- Implemented a **simplified VGG16-like CNN** with:  
  - 3 Conv2D + MaxPooling layers.  
  - Dropout layers for regularization.  
  - Dense + Softmax output for multi-class classification.  
- Used **callbacks**:  
  - EarlyStopping (to avoid overfitting).  
  - ModelCheckpoint (to save the best model).  

### 4. Results  
- Validation Accuracy improved from **0.32 → 0.92** after 42 epochs.  
- Best model saved as: **best_teeth_model.h5**

---

## 📊 Model Performance  

- **Validation Accuracy:** ~92%  
- **Final Test Accuracy:** ~97.3%  
- **Final Test Loss:** ~0.082  
- **Learning curves** show good convergence and no severe overfitting.  
- The model demonstrates strong generalization on unseen test data.  

---

## 🚀 Future Improvements  
- Experiment with **pretrained models** (ResNet, MobileNetV2, EfficientNet) for better accuracy.  
- Apply **Grad-CAM** to visualize key image regions influencing predictions.  
- Deploy the model as a **web or mobile application** for real-time teeth classification.  

---

## 📂 Project Files  

- `teeth_classification.ipynb` → Main notebook (preprocessing, training, evaluation).  
- `best_teeth_model.h5` → Saved trained model (baseline from scratch).  
- `Teeth DataSet.zip` → Dataset (7 teeth categories).  
- `Task.pdf` → Project task description.  
- `README.md` → Project documentation.  

---

## 📷 Sample Visualizations  
- Class distribution plot.  
- Example of augmented images.  
- Training & validation accuracy curves.  
- Confusion matrix on the test set.  
