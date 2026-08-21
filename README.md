🚛 PrimeRoof Building Materials
Logistics Operations & Supply Chain Performance Analysis

Transforming logistics data into actionable insights on shipment performance, product distribution, carrier efficiency, routes, and freight costs using Power BI.



![Dashboard_lmages](PrimeRoof-Building-Materials-Analysis/Dashboard_lmages/PrimeRoof_Logistics_Executive.PNG)

![Dashboard_lmages](PrimeRoof-Building-Materials-Analysis/Dashboard_lmages/PrimeRoof_Product_&_Logistics.PNG)

![Dashboard_lmages](PrimeRoof-Building-Materials-Analysis/Dashboard_lmages/PrimeRoof_Route_Efficiency.PNG)

---

📌 Table of Contents
1. [Project Overview](#project-overview)
2. [Business Problem](#business-problem)
3. [Project Objectives](#project-objectives)
4. [Project Scope](#project-scope)
5. [Tools & Technologies](#tools--technologies)
6. [Repository Structure](#repository-structure)
7. [Data Sources & Dataset](#data-sources--dataset)
8. [Data Preparation & Cleaning](#data-preparation--cleaning)
9. [Data Model & Schema](#data-model--schema)
10. [Data Analysis & KPIs](#data-analysis--kpis)
11. [Dashboard Development](#dashboard-development)
12. [Key Insights](#key-insights)
13. [Business Recommendations](#business-recommendations)
14. [Assumptions & Limitations](#assumptions--limitations)
15. [Future Enhancements](#future-enhancements)
16. [Project Deliverables](#project-deliverables)
17. [Author](#author)

---
    
1. Project Overview

The PrimeRoof Building Materials Logistics Operations & Supply Chain Performance Analysis is a Business Intelligence project developed to demonstrate how operational logistics data can be transformed into meaningful business insights using Microsoft Power BI.

The project simulates the operations of a roofing-material distribution company managing shipments across different products, warehouses, carriers, destinations, and transportation routes.

The analysis focuses on understanding:
• Shipment activity
• Product distribution
• Delivery performance
• Carrier efficiency
• Warehouse operations
• Route performance
• Freight costs
• Logistics efficiency

Rather than focusing solely on visualization, the project was designed around real-world business questions that a logistics or supply chain team could use to evaluate operational performance and identify areas for improvement.

Dataset Note: PrimeRoof Building Materials Ltd. and the dataset used in this project are simulated and were created for portfolio and learning purposes.

---
2. Business Problem

For a building-material distribution business, logistics performance directly affects customer satisfaction, transportation costs, and operational efficiency.

Without a centralized analytical view, management may struggle to identify:

• Why deliveries are being delayed
• Which carriers are performing efficiently
• Which routes generate high transportation costs
• Which products create the greatest logistics demand
• Which warehouses handle the highest shipment volumes
• Where transportation costs can be optimized

The purpose of this project was therefore to build a centralized logistics intelligence dashboard that allows stakeholders to monitor operations and investigate potential performance issues.

---
3. Project Objectives

The project was designed to:

• Analyze overall logistics performance.
• Monitor shipment and delivery activity.
• Evaluate on-time delivery performance.
• Understand product distribution patterns.
• Compare carrier performance.
• Analyze warehouse activity.
• Identify high-cost transportation routes.
• Examine freight-cost efficiency.
• Provide interactive management-level reporting.
• Translate operational data into actionable business recommendations.

---
4. Project Scope

The analysis covers five major areas:

📦 Shipment Operations

Analysis of shipment volumes across products, warehouses, carriers, destinations, and time periods.

🚚 Delivery Performance

Evaluation of on-time and late deliveries, average delivery time, and delivery performance across products and carriers.

🏭 Product Distribution

Analysis of the movement and transportation requirements of different roofing products.

💰 Logistics Cost

Analysis of freight expenditure across products, warehouses, carriers, and routes.

🗺️ Route Efficiency

Analysis of origin-destination routes, shipment volumes, transportation distance, and freight costs.
---

5. Tools & Technologies
• Technology	Application
• Microsoft Excel	Dataset storage and initial preparation
• Power Query	Data transformation and cleaning
• Power BI	Data modelling, analysis and visualization
• DAX	Business calculations and analytical measures
• GitHub	Project documentation and portfolio presentation

• Skills Demonstrated
Data Cleaning · Data Modelling · DAX · Power BI · Business Intelligence · Data Visualization · Supply Chain Analytics · Logistics Analysis · Business Storytelling

---
6. Repository Structure

```text
PrimeRoof-Building-Materials-Analysis/
|
├── Dashboard/
│   └── PrimeRoof_Building_Material_Analysis.pbix      # Contains the interactive Excel dashboard  
│
├── Dashboard_Images/
|   ├── Data_Model.png
│   ├── PrimeRoof_Logistics_Executive.PNG
│   ├── PrimeRoof_Product_&_Logistics.PNG
│   └── PrimeRoof_Route_Efficiency.PNG                  # Dashboard screenshots and exported visuals  
│
├── Data/
│   └── PrimeRoof_Logistics_Dataset.xlsx                # Cleaned and transformed data used for analysis and dashboard 
│
├── Documentation/
|    └── PrimeRoof_Logistics_Report.pptx               # Contains the business insights report
│
└── README.md                                           # Project documentation and overview
```
---    

7. Data Sources & Dataset

The project uses a simulated logistics dataset representing the operations of a roofing-material distribution business. The dataset covers a two-year operational period and contains 15,000 shipment records.

The dataset includes information relating to:

• Orders
• Products
• Shipment dates
• Delivery dates
• Warehouses
• Plants
• Carriers
• Origin locations
• Destination locations
• Shipment quantities
• Shipment weight
• Transportation distance
• Freight costs
• Delivery status

The dataset was structured to support both operational reporting and deeper logistics analysis.

---

8. Data Preparation & Cleaning

The dataset was prepared before being modelled in Power BI.

The preparation process included:

• Reviewing data types
• Standardizing date fields
• Checking missing values
• Reviewing duplicate records
• Validating numerical fields
• Preparing categorical fields
• Creating delivery-status classifications
• Creating a calendar table
• Creating analytical fields such as routes
• Preparing relationships between operational and supporting tables

A route field was created by combining origin and destination information, enabling route-level analysis within Power BI.

The transformation process was designed to create a reliable analytical foundation before dashboard development.

---
9. Data Model & Schema

The Power BI solution uses a star-schema approach to organize the data model.

Model Structure
                         Calendar
                            │
                            │
Products ─────────────── Orders ─────────────── Carriers
                            │
                            │
                       Warehouses
                            │
                            │
                          Plants
                            │
                            │
                        Customers

The Orders table functions as the central transactional table, while supporting dimensions provide additional context for analysis.

This structure enables interactive filtering and analysis across:

Product → Shipment → Warehouse → Carrier → Route → Destination

The model was designed to improve report performance, maintainability, and analytical flexibility.

![Dashboard_lmages](PrimeRoof-Building-Materials-Analysis/Dashboard_lmages/Data_Model.png)

---
10. Data Analysis

The analysis was built around practical logistics and supply chain questions.

Shipment Analysis
• How is shipment activity changing over time?
• Which products generate the highest shipment volumes?
• Which warehouses handle the most shipments?
• Which destinations receive the greatest volume?

Delivery Analysis
• What percentage of shipments are delivered on time?
• Where are delivery delays concentrated?
• How does delivery performance differ between products?
• Which carriers provide stronger delivery performance?

Cost Analysis
• Which products generate the highest freight costs?
• Which warehouses have the greatest transportation expenditure?
• Which routes are most expensive?
• How does freight cost relate to transportation distance?

Carrier Analysis
• Which carriers handle the greatest shipment volumes?
• Which carriers have stronger delivery performance?
• Are higher shipment volumes associated with higher freight efficiency?

---
11. Dashboard Development

The final Power BI report consists of three focused analytical pages.

01 — Logistics Executive Overview

Overall Logistics & Delivery Performance

This page provides a management-level view of the logistics operation.

It brings together shipment activity, delivery performance, freight expenditure, warehouse activity, carrier activity, and destination distribution.

The purpose is to allow decision-makers to quickly understand the overall operational situation before drilling into specific areas.

![Dashboard_lmages](PrimeRoof-Building-Materials-Analysis/Dashboard_lmages/PrimeRoof_Logistics_Executive.PNG)
---
02 — Product & Delivery Performance

Product Distribution & Delivery Performance

This page connects the organization's roofing products with its logistics operations.

The analysis examines product shipment volumes, transportation weight, freight costs, destination distribution, and delivery performance.

This helps identify how different products contribute to the company's logistics requirements.

![Dashboard_lmages](PrimeRoof-Building-Materials-Analysis/Dashboard_lmages/PrimeRoof_Product_&_Logistics.PNG)
----
03 — Logistics Cost & Route Efficiency

Route, Carrier & Freight Cost Efficiency

The final page focuses on transportation efficiency.

It examines:

• High-cost routes
• Shipment-heavy routes
• Carrier performance
• Warehouse freight expenditure
• Transportation distance
• Freight-cost relationships

This page is designed to help identify opportunities for cost control and logistics optimization.

![Dashboard_lmages](PrimeRoof-Building-Materials-Analysis/Dashboard_lmages/PrimeRoof_Route_Efficiency.PNG)

---

12. Key Insights

The analysis highlighted several areas requiring management attention.

🔴 Delivery Reliability

The overall on-time delivery performance indicates a significant opportunity to improve delivery reliability.

This suggests that management should investigate potential causes of delays across carriers, routes, warehouses, and operational processes.

📦 High Logistics Volume

The operation handled a substantial volume of roofing-material shipments and transportation weight during the analysis period.

This reinforces the importance of effective shipment planning and transportation coordination.

💰 Freight Cost Exposure

Freight expenditure represents an important area for operational optimization.

Breaking costs down by product, carrier, warehouse, and route provides greater visibility into where transportation spending is concentrated.

🚚 Carrier Performance Differences

Carrier-level analysis reveals differences in delivery performance and transportation activity.

This creates an opportunity to evaluate carriers using both service quality and cost efficiency.

🗺️ Route-Level Cost Variation

Some routes contribute more significantly to freight expenditure than others.

Route-level analysis provides a foundation for reviewing transportation planning and identifying potential cost-saving opportunities.

---

13. Business Recommendations

Based on the analysis, the following actions could improve logistics performance:

1. Strengthen Delivery Performance Monitoring

Establish regular monitoring of on-time delivery by carrier, route, warehouse, and product.

2. Introduce Carrier Performance Scorecards

Evaluate carriers using a combination of:

• Delivery reliability
• Transportation cost
• Average delivery time
• Shipment volume

3. Investigate High-Cost Routes

Review expensive routes to identify opportunities for:

• Route optimization
• Shipment consolidation
• Alternative carrier allocation
• Improved scheduling

4. Improve Warehouse Coordination

Monitor warehouse dispatch activity and investigate facilities associated with higher delivery delays or transportation costs.

5. Integrate Product-Level Logistics Planning

Use product weight and shipment volume when allocating transportation resources and planning dispatches.

6. Monitor Freight-Cost Efficiency

Track transportation costs relative to shipment volume and distance to identify unusual increases and potential inefficiencies.

---

14. Assumptions & Limitations

This project is a simulated portfolio project and does not represent actual PrimeRoof company operations.

Key limitations include:

• Dataset values are simulated.
• Carrier performance does not represent real-world carrier performance.
• External factors such as traffic, weather, fuel-price changes, and road conditions were not incorporated.
• Customer satisfaction was outside the project scope.
• Real-time GPS tracking was not available.
• Predictive modelling was not included in the current version.

Therefore, the findings should be interpreted as analytical demonstrations rather than actual business performance results.

---

15. Future Enhancements

Future iterations of the project could incorporate:

• Real-time shipment tracking
• GPS-based route optimization
• Fuel consumption analysis
• Fuel-price impact analysis
• Warehouse capacity utilization
• Carrier SLA monitoring
• Delivery-delay root-cause analysis
• Demand forecasting
• Freight-cost forecasting
• Predictive delivery-risk modelling
• Automated Power BI refresh
• Real-world operational data integration

These enhancements would move the project from descriptive analytics toward predictive and prescriptive logistics intelligence.

---

16. Project Deliverables

📊 Power BI Dashboard

A three-page interactive logistics and supply chain dashboard.

📁 Dataset

A 15,000-record simulated logistics dataset prepared in Excel.

🧮 DAX Documentation

A separate document containing the major analytical measures used in the Power BI model.

📸 Dashboard Screenshots

High-resolution screenshots of the completed Power BI report for portfolio presentation.

📖 Project Documentation

Business problem, methodology, insights, recommendations, assumptions, and future enhancements.


---
17. Author
Adeyemi Kaosarat Odunayo

Aspiring Data Analyst | Business Intelligence | Supply Chain & Logistics Analytics

I am building my career around using data to understand business operations, identify performance gaps, and support data-driven decision-making.

Core Skills

Excel · SQL · Power BI · DAX · Data Cleaning · Data Modelling · Data Visualization · Business Intelligence

---
Areas of Interest
• Business Intelligence
• Data Analytics
• Supply Chain Analytics
• Logistics Analytics
• Operations Analytics

------
⭐ Project Takeaway

This project demonstrates how operational logistics data can be transformed into an interactive Business Intelligence solution that helps stakeholders understand shipment performance, product distribution, carrier efficiency, transportation costs, and opportunities for operational improvement.
