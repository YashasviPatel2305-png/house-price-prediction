# house-price-prediction
A real estate valuation tool built with Linear Regression to predict Indian house prices (₹). Features explainable AI logic, BHK-based inputs, and city-tier adjustments for accurate market estimation.
# 🏠 Bharat Awas Predictor: House Price Prediction System

An interactive, web-based property valuation tool specifically designed for the **Indian Real Estate Market**. This project demonstrates the practical application of **Linear Regression** in predicting house prices based on various independent variables (features).

## 🚀 Live Demo
**[Insert your GitHub Pages Link Here]**

## 🧠 Machine Learning: Linear Regression
The system uses a **Linear Regression** model ($Y = \beta_0 + \beta_1X_1 + \beta_2X_2 ...$) implemented in JavaScript. It calculates the price by assigning specific weights (coefficients) to different property features:

- **Intercept ($\beta_0$):** ₹15,00,000 (Base Price)
- **Area Coefficient:** ₹4,500 per Sq. Ft.
- **BHK Coefficient:** ₹5,00,000 per Bedroom
- **Location Multiplier:** Tier-based adjustments (Lakhs)
- **Age Penalty:** Depreciation based on property age

## ✨ Key Features
- **Indian Currency System:** Prices are formatted in **INR (₹)** using the Indian numbering system (Lakhs/Crores).
- **BHK & City Tiers:** Customized for Indian terminology and urban geography (Tier 1, 2, and 3 cities).
- **Explainable AI (XAI):** A dedicated "Prediction Logic" panel breaks down exactly how the model reached the final price.
- **Responsive UI:** Built with **Tailwind CSS** for a modern, mobile-friendly experience.
- **Real-time Updates:** The valuation updates instantly as you adjust parameters.

## 🛠️ Tech Stack
- **Frontend:** HTML5, Tailwind CSS
- **Logic Engine:** Vanilla JavaScript
- **Icons:** FontAwesome
- **Font:** Inter (Google Fonts)

## 📊 Feature Inputs
1. **Built-up Area:** Total size in Square Feet.
2. **BHK:** Number of Bedrooms (standard Indian configuration).
3. **City Tier:** 
   - *Tier 1:* Metros like Mumbai, Delhi, Bangalore.
   - *Tier 2:* Growing hubs like Pune, Hyderabad.
   - *Tier 3:* Semi-urban or developing areas.
4. **Property Age:** Depreciation factor based on years since construction.

## 📥 Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/bharat-awas-predictor.git
