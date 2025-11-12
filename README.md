# **Bike Sales Analysis**

## **1. Project Overview**

This project focuses on analyzing **bike sales data** and building an **interactive Excel dashboard** to identify patterns in customer behavior and demographics.
The goal was to transform a raw dataset into a structured, insightful, and visually engaging dashboard that supports data-driven decision-making.

---

## **2. Dataset and Structure**

The dataset contains detailed information about individuals and their likelihood of purchasing a bike.

**Key fields include:**

* **Demographics:** ID, Marital Status, Gender, Age, Income, Education, Occupation, Region.
* **Household Information:** Home Ownership, Number of Children, Number of Cars Owned.
* **Behavioral Data:** Commute Distance and Purchase Decision (Yes/No).

To ensure smooth workflow and organization, the project was structured into four dedicated sheets:

1. **Raw Data** – Original imported dataset.
2. **Working Sheet** – Data cleaning and transformation.
3. **Pivot Tables** – Base data used for analysis.
4. **Dashboard** – Final interactive dashboard view.

---

## **3. Data Cleaning and Transformation**

Before performing analysis, the data was carefully cleaned and standardized for accuracy and consistency.

### **a. Duplicate Removal**

Duplicate entries were identified and deleted to ensure high data quality.

### **b. Standardization**

* Replaced abbreviations such as **M, S, F** with full words (**Married, Single, Male, Female**) for clarity.
* Reformatted the **Income** column to currency format for better readability.

### **c. Age Bracketing**

A new calculated column, **“Age Brackets,”** was created using **nested IF statements** to categorize customers into clear groups:

* **Adolescent:** Below 31 years
* **Middle Age:** 31–54 years
* **Old:** 55 years and above

This made age-based analysis more meaningful and easy to visualize.

---

## **4. Data Analysis and Visualizations**

After cleaning, **Pivot Tables** were used to create key visualizations for analyzing customer insights.

### **Visualization 1: Average Income per Purchase (by Gender)**

**Objective:** Understand the relationship between income, gender, and purchase behavior.

**Findings:**

* Individuals who purchased bikes generally had **higher average incomes**.
* Average income for buyers:

  * **Females:** $55,000
  * **Males:** $60,000
* Average income for non-buyers:

  * **Females:** $53,000
  * **Males:** $56,000
* Men consistently showed slightly higher earnings than women.

Charts were formatted with clear labels, currency formatting, and readable color schemes.

---

### **Visualization 2: Bike Purchases by Commute Distance**

**Objective:** Examine how commute distance affects bike purchasing decisions.

**Steps:**

* Cleaned commute categories (e.g., changed “10 miles plus” to “More than 10 miles” for logical sorting).
* Created a count-based visualization to display the number of buyers and non-buyers across commute ranges.

**Findings:**
Customers with **shorter commute distances** were more likely to purchase bikes.

---

### **Visualization 3: Bike Purchases by Age Bracket**

**Objective:** Identify which age group is most likely to purchase bikes.

**Findings:**

* The **Middle Age group (31–54 years)** accounted for the highest number of bike purchases.
* The **Adolescent group (below 30)** had the lowest number of purchases.
* Grouping ages into brackets provided a clearer, more focused visual representation.

---

## **5. Dashboard Construction and Design**

### **Design Approach**

The dashboard was designed for clarity, simplicity, and professional presentation:

* Removed gridlines for a cleaner look.
* Added a header titled **“Bike Sales Dashboard.”**
* Aligned and sized all visuals consistently using Excel’s alignment tools.
* Applied consistent colors and fonts to enhance readability.

### **Interactivity with Slicers**

To make the dashboard interactive and user-driven, **Slicers** were added for:

* **Marital Status**
* **Region**
* **Education**

All slicers were connected to multiple Pivot Tables using **Report Connections**, ensuring synchronized filtering across all visuals.

**Example Insight:**
When filtering by **Marital Status**, it was observed that married individuals earned **$8,000–$10,000 more** on average than single individuals, showing a link between marital status and purchasing power.

---

## **6. Key Insights**

* **Income** positively correlates with bike purchases — higher earners are more likely to buy bikes.
* **Middle-aged individuals** dominate the buyer group, suggesting targeted marketing opportunities for this segment.
* **Short commute distances** are associated with higher bike ownership.
* **Marital Status and Region** further influence purchasing patterns.

---

## **7. Tools and Skills Used**

* **Microsoft Excel:** Data Cleaning, Pivot Tables, Charts, Slicers, Dashboard Design
* **Functions Used:** IF, Nested IF, Text & Formatting Functions
* **Skills Demonstrated:** Data Preparation, Analytical Thinking, Visualization, Dashboard Creation

---

## **8. Conclusion**

The **Bike Sales Analysis** project showcases the ability to transform raw, unorganized data into clear, actionable insights through Excel.

The final interactive dashboard delivers a professional, data-driven summary of customer demographics and purchasing behavior — demonstrating strong analytical and visualization skills.

---

