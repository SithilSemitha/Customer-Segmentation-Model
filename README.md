

## 📌 Project Overview
This repository contains a Machine Learning project focused on **Customer Segmentation**. The goal is to divide a company's customer base into distinct groups that share similar characteristics (such as age, spending habits, or annual income). 

By identifying these segments, businesses can:
* Create targeted marketing campaigns.
* Optimize product placement.
* Improve customer retention and loyalty.

## 📊 Dataset
The model is trained on the **[e.g., Mall Customers Dataset / Online Retail Dataset]**. 
Key features used for segmentation include:
* **Customer ID**: Unique identifier.
* **Gender**: Male/Female.
* **Age**: Customer age.
* **Annual Income**: Yearly earnings.
* **Spending Score**: A score assigned by the shop based on customer behavior and spending nature.

## 🛠️ Tech Stack
* **Language:** Python
* **Libraries:** * `Pandas` & `NumPy` (Data Manipulation)
    * `Matplotlib` & `Seaborn` (Data Visualization)
    * `Scikit-Learn` (Machine Learning / Clustering)

## 🚀 Algorithms Used
In this project, we implemented the following unsupervised learning techniques:
1.  **K-Means Clustering**: Partitioning customers into *K* distinct clusters.
2.  **Elbow Method**: Used to determine the optimal number of clusters by calculating the Within-Cluster Sum of Squares (WCSS).

## 📂 Project Structure
```text
├── data/               # Raw and processed datasets
├── notebooks/          # Jupyter notebooks for EDA and Modeling
├── src/                # Python scripts for the model
├── requirements.txt    # List of dependencies
└── README.md           # Project documentation

```

## ⚙️ Installation & Usage

1. **Clone the repository:**
```bash
git clone [https://github.com/SithilSemitha/Customer-Segmentation-Model.git](https://github.com/SithilSemitha/Customer-Segmentation-Model.git)
cd Customer-Segmentation-Model

```


2. **Install dependencies:**
```bash
pip install -r requirements.txt

```


3. **Run the model:**
Open the Jupyter notebook or run the script:
```bash
jupyter notebook notebooks/segmentation_analysis.ipynb

```
