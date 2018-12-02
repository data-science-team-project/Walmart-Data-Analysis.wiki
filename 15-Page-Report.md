Walmart School Project

Background
We act as consultants for Walmart who is considering expanding in Chicago and New York. By looking at various store variables as well as the economic forecast, we want to find out what is the best expansion strategy for Walmart including product selection, store size and markdown strategies. We want to know which feature has the strongest impact to sales. 


Data Collection and Description 
We have collected for four datasets with various features collected from Kaggle. 

File Name
features.csv
store.csv
train.csv
test.csv
Features
Store
Date
Temperature
Fuel Price
Markdown 1
Markdown 2
Markdown 3
Markdown 4
Markdown 5
CPI
Unemployment
IsHoliday
Store
Type
Size
Store
Dept
Date
Weekly_Sales
IsHoliday
Store
Dept
Date
IsHoliday

Store : Store Number from 1 - 45. There are 45 stores in the data. 
Date: Last day of the week; sales associated to the date is 7 days inclusive 
Temperature: Weather, average temperature for that particular week 
Markdown 1 - 5: Anonymized data 
CPI: Consumer Price Index
Unemployment: Rate of Unemployment
IsHoliday: Whether there’s a holiday that week 
Weekly_Sales: Gross sales for 7 days inclusive of the date 
Dept: Department number 








High Level Data Manipulation and Methods Used 


GroupBy 
Linear Regression
Statsmodel 
Describe 

Others…. (we’ll fill this in once we have everything ) 


Our approach
Isolated various features and looked at potential impact to sales and product selection 
We provided a general outlook for Walmart in 2019 for their two expansions


What we want to find out the: 
Impact of CPI to Sales and Product Performance (store department)
Impact to Unemployment to Sales and Product Performance (store department)

Peipei -- provide the list of things that you want to find out 
Jeet -- provide the list of things that you want to find out 
Rohan -- provide the list of things you want to find out



Findings 

Consumer Price Index
To find out the impact of Consumer Price Index (CPI) to sales, we looked at the following features 
Weekly Sales 
Dept
CPI 

Dealing with null values 
Features that we dropped and our reasoning 
