# 🛒 Market Basket Analysis using Apriori & FP-Growth

## 📌 Project Overview
This project performs **Market Basket Analysis** using association rule mining techniques to discover relationships between products purchased together.

Two popular algorithms were implemented:
- Apriori
- FP-Growth

The goal is to:
- Identify frequent itemsets
- Generate association rules
- Compare Apriori and FP-Growth results

---

## 📁 Dataset
The dataset used in this project:"Groceries_dataset.csv"


Each transaction represents items purchased by a customer (grouped by `Member_number`).

---

## ⚙️ Technologies Used

- Python  
- Pandas  
- mlxtend  
- Matplotlib  

---

## 🔄 Data Preprocessing

Steps performed:

1. Group transactions by customer ID  
2. Convert transactions into list format  
3. Apply TransactionEncoder  
4. Transform data into one-hot encoded format  

---

## 📊 Algorithms Implemented

### 1️⃣ Apriori Algorithm
- Minimum Support: 0.02  
- Minimum Confidence: 0.3  

Generated:
- Frequent Itemsets  
- Association Rules  

---

### 2️⃣ FP-Growth Algorithm
FP-Growth was applied for faster pattern mining without candidate generation.

Generated:
- Frequent Itemsets  
- Association Rules  

---

## 📈 Visualizations

The project includes:

- Top Frequent Itemsets (Support)
- Top Association Rules (Confidence)
- Comparison plots for Apriori and FP-Growth

---

## ▶️ How to Run

Install dependencies:

```bash
pip install pandas matplotlib mlxtend
