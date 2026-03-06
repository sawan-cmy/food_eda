# Zomato Restaurant EDA

**What factors make a restaurant successful on Zomato?** We explore ratings, cost, cuisine types, and geography to find out.

This project performs Exploratory Data Analysis (EDA) on a Zomato dataset to understand the factors that correlate with restaurant success, focusing on pricing, location, and user ratings.

## 📊 Data Quality Check
Initial data checks involve inspecting for missing values within the vital attributes of the dataset to ensure data completeness and reliability for our downstream analysis.

## 💸 Cost Distribution
Analysis of the `Average Cost for two` variable. Understanding the price distribution helps identify if the majority of restaurants are budget-friendly or if there's a strong presence of fine-dining options.

## 🏙️ Restaurant Distribution by City
A quick overview of the restaurant footprint across different cities. 

🍽️ **Insight:** New Delhi dominates with 5,000+ restaurants, far ahead of other cities. This suggests a heavy market concentration. For new restaurant investors, less saturated cities like Makati or Quezon City might offer better growth opportunities.

## 🎨 Enhanced Top 10 Cities Visualization
Using Seaborn to better visualize the Top 10 cities by restaurant count, providing a beautiful and styled insight into regional market dominance.

## 💰 Cost vs Rating Analysis
Exploring the relationship between restaurant price and user ratings. A basic scatter plot analysis highlights how aggregate rating changes with respect to the dining cost. Additionally, we analyze the Top 10 cities by their *Average Aggregate Rating* to see which cities have the highest-rated dining experiences on average.

## 🌐 3D Interactive Visualization
Features an interactive 3D Plotly scatter plot visualizing:
* **X-Axis:** Average Cost for Two
* **Y-Axis:** Number of Votes
* **Z-Axis:** Aggregate Rating
* **Size:** Price Range
This interactive chart enables exploring non-linear clustering and deeper insights into highly popular versus highly rated restaurants.

## 🫧 Interactive Bubble Chart
An interactive Plotly Bubble Chart plotted on a logarithmic scale tailored for the Top 10 cities:
* Explores Cost vs. Rating 
* Bubble size represents the number of Votes.
Allows for detailed hover tooltips breaking down restaurant specifics.

---
**Tools Used:** Python, Pandas, Numpy, Matplotlib, Seaborn, Plotly Express.
