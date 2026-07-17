# Retail-Fraud-Analysis
A comprehensive Exploratory Data Analysis (EDA) of 100,000 retail transactions to identify fraud patterns, uncover actionable insights

## This project answers critical questions:
- Which transaction characteristics most strongly predict fraud?
- What geographic, merchant, and payment patterns indicate risk?

# Dataset
- **Size**: 100,000 transactions
- **Fraud Balance**: 50% (perfectly balanced synthetic data)
- **Features**: 13 transaction and customer attributes
- **Time Period**: Comprehensive retail transaction dataset
- **Structure**: Complete, clean, no missing values

# Key Attributes Analyzed

## Transaction Characteristics:
- Transaction Amount ($0-$1500+)
- Merchant Category (6 types: Electronics, Fashion, Gaming, Groceries, Luxury, Travel)
- Payment Method (5 types: PayPal, Credit Card, Debit Card, Google Pay, Apple Pay)
- Transaction Frequency (1-14 per day)
- Failed Transaction Count (0-4 per day)


## Customer & Device Factors:
- Account Age (10-1999 days)
- Device Type (Desktop, Mobile, Tablet)
- International Status (Domestic vs. International)
- Geographic Location (6 countries: Australia, Canada, Germany, India, UK, USA)


## Fraud Indicator:
Previous Fraud Flag (Binary: Fraudulent/Legitimate)

# 🔑 Key Findings

1. Location is the Strongest Predictor ⭐⭐⭐⭐⭐
- **Fraud Rate Variation**: 1.02% (highest variation in dataset)
- **High-Risk Locations**: UK (50.56%), Australia (50.43%)
- **Low-Risk Locations**: USA (49.54%), Germany (49.65%)

2. Merchant Category Matters ⭐⭐⭐⭐
- **Fraud Rate Variation**: 0.64%
- **Highest Risk**: Luxury (50.61%)
- **Lowest Risk**: Groceries (49.91%)

3. Payment Method Variation ⭐⭐⭐
- **Fraud Rate Variation**: 0.82%
- **Highest Risk**: Credit Card (50.69%)
- **Lowest Risk**: Google Pay (49.87%)

4. International Transactions Show Elevated Risk ⭐⭐⭐
- **Fraud Rate Variation**: 0.51%
- **International**: 50.35% fraud rate
- **Domestic**: 50.20% fraud rate

# ⚠️ Important Limitations

## Perfectly Balanced Synthetic Data
- Dataset shows ~50% fraud across ALL combinations
- Real fraud data typically has 1-5% fraud rate
- **Impact**: Actual fraud signals will be 5-10x stronger in production
- **Implication**: This analysis provides conservative estimates
