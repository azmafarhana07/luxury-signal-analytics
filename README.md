# Luxury Signal Analytics

**Business Analytics Project | Marketplace & Brand Strategy**

## Overview

This project analyzes how luxury and premium brands maintain perceived exclusivity on mass e-commerce marketplaces. Using product-level marketplace data, it examines how **non-price signals**, particularly visual presentation, influence perceived luxury.

The analysis introduces a custom, interpretable metric—the **Luxury Perception Index (LPI)**—to quantify premium perception in a marketplace context.

---

## Business Question

Why do some brands retain a premium perception on marketplaces while others lose it, even when prices overlap?

This question is relevant to brand strategy teams, marketplace merchandising teams, and business analysts working on pricing, presentation, and positioning decisions.

---

## Dataset

The analysis uses fashion product catalog data from a large Indian marketplace, including:

* Product name and brand
* Price (INR)
* Number of product images
* Product descriptions

Brands were classified into **Luxury**, **Premium**, and **Mass** tiers based on market positioning and brand equity.

---

## Methodology

### 1. Brand Tier Classification

Brands were categorized into tiers using market positioning logic. Because brand names appear in multiple variants across product lines, **keyword-based matching** was used instead of strict string matching to ensure robust classification.

---

### 2. Feature Engineering

Two primary luxury signals were engineered:

* **Price Premium**
  Product price relative to the average price within its tier, capturing contextual pricing rather than absolute cost.

* **Visual Minimalism**
  Inverse of the number of product images, used as a proxy for restrained, premium presentation.

---

### 3. Luxury Perception Index (LPI)

A composite **Luxury Perception Index (LPI)** was constructed using a weighted combination of price premium and visual minimalism.

The index was intentionally designed to be **simple and interpretable**, aligning with Business Analyst workflows focused on decision support rather than predictive modeling.

---

### 4. Validation and Robustness

To ensure reliability:

* Alternative weighting schemes were tested
* Tier-level results were compared
* Signal decomposition was performed to identify primary drivers

Results were found to be stable across specifications.

---

## Key Findings

1. **Visual presentation, not price, is the primary driver of premium perception on marketplaces**
   Price premium was nearly identical across tiers, while visual minimalism explained most of the variation in LPI.

2. **Premium brands slightly outperform luxury brands in marketplace contexts**
   This suggests premium brands may be better optimized for marketplace dynamics, while traditional luxury signals can be diluted outside brand-owned channels.

3. **Product category influences luxury signaling effectiveness**
   Accessories, watches, and fragrance brands retain premium perception more effectively than apparel-heavy or utility-focused brands.

---

## Business Implications

* Brands operating on mass marketplaces should prioritize disciplined visual presentation over price increases to preserve premium perception.
* Luxury brands may require differentiated marketplace strategies to avoid signal dilution.
* Marketplaces can apply similar indices to inform merchandising, brand placement, and presentation guidelines.

---

## Project Structure

```
luxury-signal-analytics/
│
├── data/
│   └── base_products.csv
│
├── notebooks/
│   └── luxury_signal_analytics.ipynb
│
├── luxury_signal_analytics_summary.md
│
└── README.md
```

---

## Tools and Technologies

* Python
* pandas
* matplotlib
* scikit-learn
* Jupyter Notebook (VS Code)

---

## Author Note

This project was designed to reflect Business Analyst best practices, emphasizing interpretability, robustness, and actionable insights over model complexity.
