# U.S. National Parks Visitation and Fatalities Analysis




## Table of Contents
* [PowerBI Dashboard](#PowerBI-dashboard)
* [PowerPoint](#PowerPoint-Link)
* [Project Motivation](#Project-Motivation)
* [Key Questions Explored](#Key-Questions-Explored)
* [Data Preparation and Normalization](#Data-Preparation-and-Normalization)
* [Challenges Encountered](#Challenges-Encountered)
* [Tools and Technologies](#Tools-and-Technologies)
* [Data Sources](#data-sources)
* [Conclusion](#conclusion)


## PowerPoint Link
- [National Park PowerPoint](https://1drv.ms/p/c/49f972fb97a82c53/IQBNUVPjq9QbRrMA9sh0HbUdARH6JDUJK7O7ofN45eqWhf8?e=ZdRLWN)
## PowerBI Dashboard
- [PowerBI Dashboard](https://app.powerbi.com/view?r=eyJrIjoiMzhmN2E1NTEtNjVlOS00OWYxLWIwNzEtNjhiMDNkNGQ3Nzk1IiwidCI6IjEwMWRhNTg3LTE4NDMtNGY1Mi04YjhhLTE3YjA2OWM2NmQzMyIsImMiOjJ9)

## Project Motivation:
As someone who enjoys outdoor recreation and visiting national parks, I was curious about the impact of increasing visitor numbers on safety. Having seen reports of accidents and fatalities, I wanted to explore trends in visitation and deaths, identifying which parks are most affected and why. This project focuses on top parks for visitation and fatalities, examining push factors like park hazards and pull factors like popularity and infrastructure.
Push factors for fatalities include:
- Environmental hazards
- Human factors

Pull factors include:
- Scenic beauty
- Accessibility
- Recreational opportunities

## Key Questions Explored:
1) Which parks have the highest visitation volumes?
2) Which parks have the highest fatality rates per visitor?
3) What are the top causes of death in national parks?
4) How does visitation volume correlate with fatality rates and causes, such as in popular vs. remote parks?

## Data Preparation and Normalization
The datasets covered years from 2007 to 2024. I focused on the full range for trends but emphasized 2019-2024 for recent insights, aggregating annual data into totals and rates. Using Python, I created dataframes to filter top parks, calculate rates, and normalize causes of death. Initially, I planned to compare pre- and post-pandemic years, but similarities in patterns led me to use the broader dataset for stronger correlations.

## Challenges Encountered
Cleaning data in Python was challenging, especially merging visitation and fatality datasets with inconsistent formats. Calculating per-visitor rates required handling large numbers and missing values. Integrating maps in PowerBI for geographic visualization took time to troubleshoot, and ensuring accurate projections for rates was another issue.

## Tools and Technologies
1) Python / Pandas - for data exploration, normalization, aggregation, and plotting
2) PowerBI - for creating an interactive dashboard with filters and visuals
3) PowerPoint - for the presentation slides and speaker notes
4) Git - for version control

## Data Sources
The following resources provided the core datasets for this project:

1) NPS Mortality Data from 2007 - 2024 
https://www.nps.gov/aboutus/mortality-data.htm
2) NPS Visitation Data from 1904 - 2024
https://irma.nps.gov/Stats/SSRSReports/National%20Reports/Annual%20Visitation%20and%20Record%20Year%20by%20Park%20(1904%20-%20Last%20Calendar%20Year)

## Conclusion
In conclusion, visitation volume influences fatality rates and causes in nuanced ways. Higher volumes in popular parks like Great Smoky Mountains or Yosemite lead to more absolute fatalities—often from falls, crashes, or drownings—due to increased exposure. However, these parks have lower per-visitor rates thanks to robust infrastructure, signage, and patrols. Conversely, remote parks like North Cascades or Denali show higher rates because low visitation means fewer resources, amplifying inherent dangers like avalanches or rockfalls. Overall, volume doesn't directly spike rates; park type, visitor preparedness, and management are key. To enhance safety, focus on education for high-risk activities and targeted investments in remote areas.