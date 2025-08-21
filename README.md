🩺 Unsupervised Anomaly Detection on Healthcare Dataset
📌 Overview

This project focuses on detecting anomalies in healthcare providers’ data using unsupervised machine learning techniques. The main goal is to identify irregular patterns that could indicate potential fraud, errors, or abnormal activities within the dataset.


⚙️ Techniques Used

I explored multiple anomaly detection algorithms to evaluate their performance on the healthcare dataset:

Z-Score Method – Statistical approach to detect anomalies based on standard deviation.

Interquartile Range (IQR) – Identified outliers by analyzing data spread and quartiles.

K-Means Clustering – Applied unsupervised clustering to spot deviations.

DBSCAN – Density-based clustering approach for detecting non-linear anomalies.

Principal Component Analysis (PCA) – Used for dimensionality reduction and anomaly visualization.

Isolation Forest (Best Performing) – Tree-based model designed specifically for anomaly detection.


🏆 Best Performing Algorithm

After experimenting with the above methods, Isolation Forest gave the most reliable results on this dataset, effectively capturing subtle anomalies while handling high-dimensional healthcare records.


📊 Dataset

The dataset contains anonymized healthcare provider records. Preprocessing steps included:

Handling missing values

Removing duplicates

Dealing with noise and outliers

Feature scaling for consistency


🚀 Results & Findings

Isolation Forest achieved the highest anomaly detection accuracy compared to other methods.

Z-Score and IQR methods worked well for numerical columns but struggled with complex patterns.

Clustering methods like K-Means and DBSCAN provided insights into data distribution but were less effective for anomaly labeling.

PCA helped visualize anomalies but was not a standalone solution.


🔮 Future Work

Experiment with Autoencoders (Deep Learning) for anomaly detection.

Test Hybrid Models combining statistical + machine learning approaches.

Explore domain-specific features to improve interpretability.


📂 Project Structure
Anomoly_detection_Infosys_internship/
│── data/              # Dataset files (not uploaded due to privacy)  
│── notebooks/         # Jupyter notebooks for each method  
│── results/           # Visualizations and evaluation reports  
│── src/               # Python scripts for preprocessing & models  
│── README.md          # Project documentation  



👨‍💻 Author

Ayush Kumar
Internship Project – Infosys Sprinboard internship 5.O
Main repo-link: https://github.com/malay42/Unsupervised-Anomaly-Detection-on-Healthcare-providers-data_Infosys_Internship_Oct2024
