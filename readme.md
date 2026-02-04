# **Smart Electricity Bill Anomaly Detector**

##### 📌Project Overview



This project focuses on detecting abnormal electricity consumption patterns using unsupervised machine learning.

Instead of predicting electricity bills, the system identifies unusual monthly usage that may indicate appliance faults, excessive consumption, or meter issues.



##### 🎯Objective



* Convert raw minute-level electricity data into monthly usage
* Identify anomalous consumption months
* Use machine learning without labeled anomaly data



##### 📂Dataset



Source: Kaggle – Individual Household Electric Power Consumption Dataset



Description:

Contains minute-wise electricity usage readings of a household including power, voltage, and sub-metering information.



##### 🛠️Technologies Used



* Python
* Pandas, NumPy
* Matplotlib, Seaborn
* Scikit-Learn
* Jupyter Notebook



##### 🔄Project Workflow



1. Data loading and cleaning
2. Date-time conversion and indexing
3. Feature engineering
4. Monthly aggregation of electricity usage (kWh)
5. Exploratory data analysis (EDA)
6. Anomaly detection using Isolation Forest
7. Visualization of normal vs anomalous months
8. Result analysis and conclusions



##### 🤖Machine Learning Approach



Algorithm: Isolation Forest



Type: Unsupervised Learning



Reason for choice:

Real-world electricity data does not contain labeled anomalies. Isolation Forest effectively detects abnormal patterns by isolating rare data points.



##### 📊Results



The model successfully detected abnormal months in electricity consumption.



Anomalies were observed during months with unusually high or low usage compared to historical patterns.



Normal seasonal usage spikes were not incorrectly classified as anomalies.



##### 🧠Key Insights



* Not all high usage months are anomalies; recurring seasonal patterns are considered normal.



* Anomaly detection depends on overall behavior rather than sudden spikes alone.



* The model can assist in early detection of unusual consumption trends.



##### 🏁Conclusion



This project demonstrates how unsupervised machine learning can be applied to real-world electricity data to identify abnormal usage patterns.

Such systems can help households and utility providers monitor consumption, detect faults early, and reduce unexpected billing issues.



🚀Future Enhancements



* Add seasonal features (summer/winter indicators)



* Compare ML-based detection with threshold-based methods



* Extend the model to daily or weekly anomaly detection



##### 📎Files



* electricity\_anomaly\_detection.ipynb – Jupyter Notebook



* final\_anomaly\_results.csv – Monthly anomaly detection results
