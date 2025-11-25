# AI-Fault-Detection-ML
 
**Machine Learning-based Fault Detection in Electrical Power Lines using Kaggle Dataset**  
A complete ML training pipeline with preprocessing, analysis, and Raspberry Pi deployment.

---

## 📌 Overview  
This project builds an **AI-driven fault detection system** for electrical power lines using a Kaggle dataset.  
The aim is to automatically identify power system faults to enhance reliability and support smart-grid automation.

The ML model classifies:

- ⚡ **Line-to-Ground (LG) Fault**
- ⚡ **Line-to-Line (LL) Fault**
- ⚡ **Double Line-to-Ground (DLG) Fault**
- ⚡ **Three-Phase (3ϕ) Fault**
- ⚡ **Normal Condition**

The project includes:

- Data preprocessing  
- Feature engineering  
- Model training  
- Model evaluation  
- Fault prediction  
- Raspberry Pi deployment for real-time monitoring  

---

## 📂 Dataset  
Kaggle dataset containing labeled fault signals from electrical power systems.  
(You can add your dataset link here if public.)

---

## 🧠 Machine Learning Pipeline  
### ✔ Data Preprocessing
- Handling missing values  
- Normalization / standardization  
- Noise filtering  
- Train-test split  

### ✔ Model Training
- RandomForest / SVM / XGBoost (your chosen model can be written here)
- Hyperparameter tuning  
- Cross-validation  

### ✔ Evaluation Metrics
- Accuracy  
- Precision  
- Recall  
- Confusion Matrix  
- Classification Report  

---

## 🚀 Raspberry Pi Deployment  
The trained model is exported and deployed on **Raspberry Pi** to perform live fault classification using incoming grid signal data.

Deployment includes:

- Python fault detection script  
- Real-time data reading  
- On-device inference  
- GPIO integration for alerting mechanism  

---

## 🛠️ Tech Stack  
- Python  
- NumPy, Pandas, Scikit-Learn  
- Matplotlib / Seaborn  
- Jupyter Notebook  
- Raspberry Pi (Python GPIO)  

---

## 📦 Project Structure  

AI-Fault-Detection-ML/
│── data/ # Raw & processed Kaggle dataset
│── notebooks/ # Exploratory data analysis & model training
│── src/
│ ├── preprocess.py # Data preprocessing pipeline
│ ├── train_model.py # ML model training script
│ ├── evaluate.py # Metrics & performance evaluation
│ └── predict.py # Fault prediction script
│── raspberry-pi/
│ └── deploy.py # Deployment code for Raspberry Pi
│── models/ # Saved trained models (.pkl)
│── README.md # Project documentation
│── requirements.txt # Libraries used


## 📈 Results  
- ⚠ High accuracy in detecting all 5 fault categories  
- 📊 Confusion matrix shows strong class separation  
- 🚀 Highly optimized for edge devices (Raspberry Pi)

## 🔮 Future Improvements  
- Integration with IoT cloud platform (Azure/AWS IoT)  
- Real-time dashboard for monitoring  
- Deep learning version using LSTM/CNN  
- Fault severity prediction  

## 🤝 Contributing  
Pull requests are welcome. For major changes, please open an issue first to discuss.

## 📄 License  
This project is licensed under the **MIT License**.

## 👨‍💻 Author :Bhavesh Patil**  
AI/ML • Data Science • Electrical Engineering • Robotics 
