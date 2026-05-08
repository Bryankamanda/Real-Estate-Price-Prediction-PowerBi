
#  Real Estate Price Prediction Project (Excel + Power BI)

##  Project Overview

This is a **continuous data science project** focused on analyzing real estate prices in Kenya.
The dataset was first cleaned in **Excel** and then used to create a simple **exploratory Power BI dashboard**.

The purpose of this phase is not modeling yet, but to **understand how key property features influence average selling price**.

---

#  Objective of This Visualization

To explore how the following factors affect property prices:

* Bedrooms
* Property Type (Villa, House, Townhouse)
* Location
* Amenities (Gym, Pool, DSQ, Garden, En Suite)

---

#  Key Insights From Analysis

## 1.  Location strongly influences price

* **Most expensive locations:**

  * Muthaiga (highest)
  * Bofa
  * Westlands

* **Cheapest locations:**

  * Kamangu
  * Nakuru
  * Kisaju

 Clear indication that **location is a dominant pricing factor** in the Kenyan real estate market.

---

## 2.  Bedrooms vs Price Relationship

* In general, **price increases as number of bedrooms increases**
* However, this trend is not perfectly linear

###  Exception:

* **Villas do not follow a strong bedroom-price correlation**

  * Suggests villas are priced more on **luxury/location/land size** rather than bedrooms alone

---

## 3.  Property Type Distribution

Across the dataset:

* Houses: **889 listings**
* Townhouses: **490 listings**
* Villas: **261 listings**
* Not specified: **207 listings**

 Insight:

* Houses dominate the market supply
* Villas are fewer but likely positioned in premium segments
* A significant portion of listings lack property type classification (data quality issue)

---

## 4.  Additional Insights from Dashboard

* Properties with **premium locations consistently show higher average prices regardless of bedrooms**
* Amenities (gym, pool, garden, DSQ) appear to **add value but are secondary to location and property type**
* Market is **highly skewed**, with a few high-value locations driving price extremes

---

#  Project Status

 **This is an ongoing project**

This visualization represents an **early exploratory phase** of the dataset.

Current focus:

* Understanding relationships between variables
* Identifying patterns in pricing behavior

Next phases will include:

* Full machine learning model (price prediction)
* Feature importance analysis
* Model evaluation (MAE, RMSE)
* Deployment-ready prediction system

---

#  Data Preparation Note

Before visualization:

* Dataset was cleaned in Excel
* Missing values handled
* Property types standardized
* Prices converted into numeric format
* Binary features created for amenities (gym, pool, DSQ, garden, etc.)

---

#  Tools Used

* Microsoft Excel (Data Cleaning & Feature Engineering)
* Power BI (Visualization)
* Manual feature extraction using Excel formulas

---

#  Key Takeaway

This analysis clearly shows that:

 **Location is the strongest driver of real estate pricing in this dataset, followed by property type and bedroom count.**

---

#  Author

**Bryan Kamanda**

