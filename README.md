**Overview**
This project analyses transactional sales data from three different stores in New York City to identify customer demand trends and revenue patterns. The analysis focuses on hourly sales behavior, product performance, seasonal trends, and differences between store locations.
The dataset contains over 149,000 transactions between January and June 2023.

**Business Objective**
The goal of this project was to examine sales behavior of multiple coffee shops based in New York and generate recommendations related to:
Peak demand periods
Seasonal sales trends
Staffing efficiency

**Tools and Technologies**
Python
Pandas
Numpy
Seaborn
Matplotlib

**Dataset Information**
Dataset name: Coffee Shop Sales.csv
Rows: 149,116
Time Period: January 2023 - June 2023
Locations: Astoria, Lower Manhattan, Hell’s Kitchen

**Key Variables**
Transaction time
Transaction date
Product detail
Product category
Store location
Transaction quantity
Unit price
Revenue

**Data Cleaning**
Converted transaction date and time columns into datetime format
Verified numeric consistency for quantity and pricing fields
Checked for missing values
Created a new revenue variable using:
revenue = transaction_qty x unit_price

**Key Findings**
Peak Demand Hours
All locations experienced peak demand between 8AM and 10AM
Transaction volume during peak hours increased approximately 77.6% above average hourly levels
Sales declined noticeably after 11AM
Product Performance
Coffee generated the largest share of revenue (38.6%)
Tea products accounted for 28.1% of total revenue
Food products contributed 11.8% of total revenue
Specialty items such as dark chocolate beverages ranked among the top revenue-generating products
Seasonal Trends
January and February consistently showed the lowest sales levels
Revenue gradually increased through June across all locations
Store Comparisons
Hell’s Kitchen generated the highest total revenue
Astoria maintained comparable revenue despite shorter operating hours
Lower Manhattan showed a sharper evening decline in demand compared to the other locations

**Operational Recommendations**
Increase staffing during peak demand hours (8AM–10AM)
Continue promoting tea and specialty beverage products
Increase promotional activity during January and February
Adjust evening staffing for Lower Manhattan to improve efficiency

**Visualizations included**
Total daily revenue
Total revenue by location
Hourly Sales Patterns by Location
Order Per Hour of Day
Revenue Contribution by Product Category

**Repository Structure**
coffee-shop-sales-analysis/
│
├── Coffee Shop Sales.csv/
├── Coffee_Location_Project_Official.ipynb/
├── Coffee Project Report.pdf/
└── README.md

**Future Improvements**
Predictive demand analysis
Customer segmentation analysis
Inventory optimization

**Author**
Brady Schultz



