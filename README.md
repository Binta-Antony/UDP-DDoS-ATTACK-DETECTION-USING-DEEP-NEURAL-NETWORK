# 🚨 DDoS Attack Detection using Machine Learning

## 📌 Project Overview
Distributed Denial of Service (DDoS) attacks flood a target network with malicious traffic, causing service degradation or outages.

This project develops a machine learning model capable of distinguishing between:

🟢 Benign Network Traffic  
🔴 DDoS Attack Traffic

The goal is to support real-time cyber threat detection and improve network security.

---

## 💼 Business Problem
Modern organizations generate enormous volumes of network traffic, making manual inspection impossible.

An automated DDoS detection system can:

✅ Detect attacks in real time  
✅ Reduce downtime and service disruption  
✅ Improve network availability  
✅ Support Security Operations Center (SOC) teams  
✅ Minimize financial and reputational damage

---

## 📊 Dataset
This project uses the CIC-DDoS2019 dataset developed by the Canadian Institute for Cybersecurity and obtained from Kaggle.

📂 Dataset: CIC-DDoS2019  
🌐 Source: Kaggle

---

## ⚙️ Methodology

### 🧹 Data Preprocessing
- 🗑️ Removed missing values
- 🏷️ Encoded target labels
- 📏 Performed feature scaling
- 🔀 Applied train-validation-test split
- ⚖️ Used stratified sampling to preserve class distribution

### 📈 Feature Engineering
Example network traffic features include:

📌 Flow Duration  
📌 Total Forward Packets  
📌 Total Backward Packets  
📌 Flow Bytes/s  
📌 Flow Packets/s  
📌 Packet Length Statistics  
📌 Inter Arrival Time Statistics  
📌 Flag Counts

### 🤖 Model Development
Several machine learning algorithms were evaluated to identify the best-performing classifier.

### 🏋️ Model Training
- 🔄 Cross-validation
- 🎯 Hyperparameter tuning
- ⚖️ Performance comparison across models

---

## 📏 Evaluation Metrics
Model performance was evaluated using:

📊 Accuracy  
🎯 Precision  
🔍 Recall  
⚖️ F1 Score  
📉 Confusion Matrix

These metrics ensure both high attack detection capability and low false alarm rates.

---

## 🛠️ Technologies Used
🐍 Python  
🐼 Pandas  
🔢 NumPy  
📊 Scikit-learn  
📉 Matplotlib  
📈 Seaborn  
📓 Jupyter Notebook

---
## 📈 Results
🚀 The model achieved excellent classification performance and demonstrated strong capability in distinguishing malicious traffic from legitimate traffic.

---

## 🔮 Future Improvements
🔹 Multi-class attack classification  
🔹 Real-time traffic monitoring  
🔹 Integration with intrusion detection systems  
🔹 Deployment using cloud services

---

## 👩‍💻 Author
**Binta Antony**

🎓 MSc Data Science, Artificial Intelligence and Digital Business  
🏫 GISMA University of Applied Sciences  
📍 Berlin, Germany
