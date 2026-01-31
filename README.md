# Food Delivery Data Analysis - Hackathon Project

## 📊 Project Overview

This project demonstrates a complete data analysis pipeline for food delivery data, involving data integration from multiple sources, data cleaning, and comprehensive analysis to answer business questions.

## 🎯 Objective

Merge and analyze data from three different sources:
- **orders.csv** - Transactional data (10,000 orders)
- **users.json** - User master data (3,000 users)
- **restaurants.sql** - Restaurant master data (500 restaurants)

## 📁 Repository Contents

- `Food_Delivery_Analysis_Hackathon.ipynb` - Complete Jupyter Notebook with all analysis
- `final_food_delivery_dataset.csv` - Final merged dataset (output)
- `README.md` - This file

## 🔧 Technologies Used

- **Python 3.x**
- **Pandas** - Data manipulation and analysis
- **SQLite3** - SQL data extraction
- **JSON** - JSON data parsing
- **Matplotlib/Seaborn** - Data visualization (optional)

## 📋 Data Pipeline

### Step 1: Load Data from Multiple Sources
- CSV file (orders)
- JSON file (users)
- SQL file (restaurants)

### Step 2: Data Merging
- **First merge**: orders + users (on `user_id`, left join)
- **Second merge**: result + restaurants (on `restaurant_id`, left join)

### Step 3: Data Preprocessing
- Parse dates
- Create derived columns (year, month, quarter)
- Create rating ranges

### Step 4: Analysis
Answer 10 multiple choice questions based on the merged dataset

## 📊 Key Findings

### Multiple Choice Question Answers:

1. **City with highest revenue (Gold members)**: Chennai (₹1,080,909.79)
2. **Cuisine with highest avg order value**: Mexican (₹808.02)
3. **Users with orders > ₹1000**: > 2000 users (2,544)
4. **Rating range with highest revenue**: 4.6 – 5.0 (₹2,197,030.75)
5. **City with highest avg order (Gold)**: Chennai (₹808.46)
6. **Cuisine with fewest restaurants**: Chinese (120 restaurants)
7. **Percentage of Gold member orders**: 50% (4,987/10,000)
8. **Restaurant with high avg, <20 orders**: Ruchi Foods Chinese
9. **Highest revenue combination**: Gold + Italian cuisine (₹1,005,779.05)
10. **Quarter with highest revenue**: Q3 Jul–Sep (₹2,037,385.10)

### Additional Statistics:

- **Total Orders**: 10,000
- **Distinct Users**: 2,883
- **Total Revenue**: ₹8,011,624.12
- **Gold Member Orders**: 4,987 (49.87%)
- **Regular Member Orders**: 5,013 (50.13%)
- **Average Order Value**: ₹801.16

## 🚀 How to Run

### Prerequisites
```bash
pip install pandas numpy matplotlib seaborn
```

### Running the Notebook
1. Clone this repository
2. Place the data files (orders.csv, users.json, restaurants.sql) in the same directory
3. Open `Food_Delivery_Analysis_Hackathon.ipynb` in Jupyter Notebook
4. Run all cells sequentially

### Expected Output
- `final_food_delivery_dataset.csv` - Merged dataset with 10,000 rows

## 📈 Dataset Schema

### Final Merged Dataset Columns:
- `order_id` - Unique order identifier
- `user_id` - User identifier
- `restaurant_id` - Restaurant identifier
- `order_date` - Date of order
- `total_amount` - Order value in ₹
- `name` - User name
- `city` - User city (Bangalore, Chennai, Hyderabad, Pune)
- `membership` - Membership type (Gold, Regular)
- `restaurant_name` - Restaurant name
- `cuisine` - Cuisine type (Indian, Chinese, Italian, Mexican)
- `rating` - Restaurant rating (3.0 - 5.0)
- `year`, `month`, `quarter` - Derived time columns

## 📝 Data Quality Notes

- All 10,000 orders successfully merged with user data
- All 10,000 orders successfully merged with restaurant data
- No missing values in key columns after merge
- Date format: DD-MM-YYYY (converted to datetime)

## 👨‍💻 Author

Created for Data Analysis Hackathon

## 📄 License

This project is for educational purposes.

---

**Note**: Make sure to update the file paths in the notebook if your data files are in a different location.
