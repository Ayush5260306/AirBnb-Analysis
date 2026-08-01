# Airbnb Listings Analysis using Python & SQL

An end-to-end data analytics project that explores 10,480 Airbnb listings in Amsterdam, combining pandas-based EDA with SQL querying to uncover pricing patterns, host behavior, and revenue trends.

## 📌 Project Overview

This project analyzes an Airbnb listings dataset covering pricing, room types, host details, amenities, and booking availability. Using Python for cleaning and exploration, and SQL (via SQLite) to validate and cross-check findings, I investigated what drives price differences, which neighborhoods offer the best value, and whether being a "Superhost" actually pays off.

The goal was to practice and demonstrate end-to-end EDA — data cleaning, outlier handling, feature engineering, and business-focused insight generation — using pure Python and SQL, without machine learning.

## 🛠️ Tech Stack

- **Python** – data cleaning and analysis
- **Pandas & NumPy** – data manipulation and feature engineering
- **SQLite** – SQL querying on the cleaned dataset
- **Matplotlib & Seaborn** – data visualization

## 🗄️ Dataset

An Airbnb listings dataset (`listings.xlsx`) with 10,480 records and 24 columns, including:
- `price`, `room_type`, `neighbourhood_cleansed` – listing pricing and location
- `host_id`, `host_is_superhost`, `host_response_rate`, `host_acceptance_rate` – host details
- `amenities`, `number_of_reviews`, `Ratings` – listing features and guest feedback
- `availability_365` – booking availability used for revenue estimation

## ⚙️ Steps I Followed

### 1. Data Cleaning
- Filled missing values in host location, response rate, and acceptance rate.
- Converted host verification fields from text (`t`/`f`) to proper True/False values.
- Removed extreme price outliers (kept listings priced $0–$1,500) to prevent skewed averages.
- Checked for and confirmed no duplicate records.

### 2. Price Analysis
- Compared mean vs. median price to identify right-skewness caused by high-end outliers.
- Bucketed listings into price ranges and visualized the distribution.
- Compared price spread across room types using box plots.

### 3. Room Type & Neighbourhood Analysis
- Queried total reviews and average ratings by room type using SQL.
- Identified the top 5 most expensive and top 5 cheapest neighbourhoods by median price.
- Calculated price variability (IQR) by neighbourhood.
- Segmented neighbourhoods into Luxury, Overpriced, Best Value, and Poor Value tiers based on price vs. rating.

### 4. Feature Engineering & Amenities
- Parsed the amenities column into individual counts and identified the 10 most common amenities.
- Measured the relationship between amenity count and price.
- Identified which individual amenities are associated with the highest average price.

### 5. Host Behavior Analysis
- Categorized hosts by listing volume (1, 2–5, 6–20, 20+ listings) to study market concentration.
- Compared median price, response rate, and total reviews between Superhosts and regular hosts.
- Analyzed instant-booking adoption and the relationship between host acceptance rate and ratings.

### 6. Revenue Estimation
- Engineered `est_nights_booked`, `occupancy_rate`, and `est_annual_revenue` from availability data.
- Compared estimated revenue by room type and identified the top 10 highest-earning listings.
- Ranked neighbourhoods by median estimated revenue.
- Calculated the percentage of listings earning below $10,000 annually.

## 📊 Key Insights and Improvement

- Median nightly price is $248, but the average ($292) is pulled up by high-priced outliers — the market is right-skewed.
- Entire homes have the widest price range and the highest average rating (4.83/5), while shared rooms are consistently the cheapest.
- Zuid, Centrum-West, and Centrum-Oost are the priciest neighbourhoods; Gaasperdam-Driemond and Bijlmer-Centrum offer the best value, with ratings nearly as high at a much lower price.
- 93% of hosts manage only one listing, showing the market is dominated by individual hosts rather than large operators.
- Superhosts charge ~17% less than regular hosts on average but earn a disproportionate share of reviews, pointing to higher booking activity and stronger guest engagement.
- Only ~15% of listings allow instant booking, and host acceptance rate shows no clear link to guest ratings.
- Entire homes generate the large majority of total estimated market revenue, with Bos en Lommer and Watergraafsmeer offering the highest revenue potential by neighbourhood.
- Roughly 10% of listings earn an estimated annual revenue below $10,000, suggesting most listings perform reasonably well.

## 📁 Repository Structure

```
├── EDA___Analysis.ipynb   # Main analysis notebook
├── listings.xlsx          # Raw dataset
├── airbnb.db              # Database File with listings data
├── README.md              # Project documentation
```

## 🔗 Connect

- GitHub: [Ayush5260306](https://github.com/Ayush5260306)
- LinkedIn: [ayushkumar526](https://linkedin.com/in/ayushkumar526)
