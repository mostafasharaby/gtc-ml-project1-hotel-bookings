# GTC ML Project 1 - Hotel Bookings Data Cleaning & Preprocessing

This repository contains the solution for **GTC Machine Learning Project 1**, where the task was to clean and preprocess the **hotel_bookings.csv** dataset.

## 📌 Project Overview
The goal of this project is to demonstrate **data cleaning and preprocessing skills** by handling missing values, inconsistent data, outliers, duplicates, and performing basic feature engineering.

## 📂 Repository Structure
- `hotel_bookings_cleaning.ipynb` → Jupyter Notebook with full code, explanations, and visualizations.
- `hotel_bookings.csv` → Original dataset (uploaded as provided).
- `cleaned_hotel_bookings.csv` → Cleaned dataset after preprocessing.
- `README.md` → Project documentation.

## 🛠️ Steps Performed
1. **Loading Dataset** – Read the CSV into a Pandas DataFrame.
2. **Handling Missing Values** – Filled missing values in `children`, `country`, `agent`, and `company`.
3. **Handling Inconsistent Data** – Converted data types, ensured no negative values in numerical columns.
4. **Outlier Detection & Removal** – Identified outliers in `adr` (Average Daily Rate) using a boxplot and removed extreme values.
5. **Date Conversion** – Converted `reservation_status_date` into proper datetime format.
6. **Removing Duplicates** – Dropped duplicate records.
7. **Feature Engineering** – Created new features:
   - `total_guests` = adults + children + babies
   - `total_stay_nights` = stays_in_weekend_nights + stays_in_week_nights
8. **Data Consistency Checks** – Ensured total guests ≥ 1.
9. **Exporting Clean Data** – Saved cleaned dataset as `cleaned_hotel_bookings.csv`.
10. **Exploratory Data Analysis (EDA)** – Visualized hotel distribution and stay night distribution.

## 📊 Example Visualizations
- **Distribution of Hotel Types** (Resort vs. City Hotel)
- **Distribution of Total Stay Nights**

## 🚀 How to Run
1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/gtc-ml-project1-hotel-bookings.git
   cd gtc-ml-project1-hotel-bookings
   ```
2. Open the notebook in Jupyter or Google Colab.
3. Run all cells to reproduce the data cleaning and EDA process.

## ✅ Deliverables
- Notebook
- README
- Dataset (raw + cleaned)

---

👨‍💻 **Author**: Mostafa Sharaby  
📅 **Date**: September 2025
