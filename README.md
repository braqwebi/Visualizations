**Introduction**
--
According to Government data in 2023, the statistical population of New York City is approximately 8.3 million (Welcome to NYC.gov| City of New York, 2023), which made this metropolis face significant challenges related to crime and public safety. The city experienced an estimated crime rate of 2,060 arrests per 100,000 residents, reflecting efforts to control and decrease crime in one of the most densely populated and diverse urban areas in the U.S.
This project employs Tableau to analyze the NYPD Arrests Dataset (2023), sourced from NYC Public Data, to uncover patterns in arrest data reported by the New York City Police Department. The dataset provides detailed records of offenses, including demographic details, crime descriptions, borough-specific data, and legal classifications. This analysis aims to identify key trends in criminal behavior, the features of offenses, and geographic crime distribution to achieve actionable insights that could facilitate public policy and resource allocation.
The purpose of this project is to identify patterns that can navigate law enforcement strategies and community programs. Tableau visualization tools allow assessment of how factors such as offense type, borough, and time of arrest relate and impact the overall crime landscape of NYC. The dynamic outcomes will support data-driven decisions to enhance safety and equity in law enforcement practices. 
To address the real-world problem of urban crime, the research questions are posted:
- What are the most common offenses that contribute to arrests?
- Are there noticeable disparities in arrests across different racial, gender, and age groups?
- How do arrest patterns vary geographically within NYC?

**Analysis**
--
***1. NYC Arrest Overview (Jan – Sep 2023)***
<img width="985" height="702" alt="image" src="https://github.com/user-attachments/assets/385e5d85-13d3-4576-b5d4-b51f2c5d5c47" />

Tableau was utilized to create effective visualizations for analyzing arrest data. This dashboard provides a comprehensive overview of arrests in New York City, summarizing key aspects such as seasonal trends, geographic distribution, and offense types, allowing viewers to grasp the overall picture of NYC arrests briefly.
To establish a clear starting point for understanding the data, the total number of arrests is displayed in a simple and prominent format, conveying the scale of arrests in New York City intuitively. The monthly arrests chart employs a line graph to illustrate trends over time, highlighting key peaks and troughs. Notably, May recorded the highest number of arrests (20,198), while February had the lowest (16,744). The bar chart is used to clearly compare the arrest rates per 100,000 population by borough. By calculating the number of arrests for specific population sizes, it highlights the crime trends more accurately across different districts. The Bronx had the highest arrest rate per 100,000 residents (2,946), followed by Manhattan (2,482). The Top 10 Offense Types are also visualized using a bar chart, ensuring clarity in comparison. The most frequent offenses were Assault 3 and Related Offences, followed by Petit Larceny, Felony Assault, and Dangerous Drugs. Third-degree assault, categorized as a Class A misdemeanor, includes incidents involving intentional physical harm or cases where injuries were caused by reckless use of dangerous weapons or instruments (Stephen Bilkis & Associates, n.d.).
This dashboard leverages visual elements effectively to present arrest data in an intuitive and actionable format, enabling deeper insights into New York City's crime dynamics.

***2. Arrest by Demographics***
<img width="923" height="749" alt="image" src="https://github.com/user-attachments/assets/968c2f08-4eae-4fe0-bf46-6ac82a8f61f0" />

This dashboard highlights the disparities in arrest patterns in New York City, with a particular emphasis on the overrepresentation of Black and Hispanic men.
To immediately convey the significant number of arrests among Black and Hispanic men, the total count is prominently displayed at the top of the visualization in a clear and straightforward format. Beneath this, the bar chart ranks the most common offenses committed by these demographics, effectively identifying key trends. The data indicates that Assault 3 and Related Offenses is the most frequent charge, followed by Petit Larceny. The top-right heatmap illustrates the proportion of arrests across racial groups, using a gradient to intuitively represent these disparities. Black individuals account for the highest percentage (39.17%), followed by White Hispanic (20.49%) and Black Hispanic (8.09%), collectively comprising nearly 70% of arrests. Meanwhile, the bar chart on the right highlights a significant gender disparity, with male arrests far exceeding those of females.
This visualization underscores the critical inequities in arrest patterns within New York City, particularly the disproportionate representation of Black and Hispanic men. Through clear graphical displays, it emphasizes the significant overrepresentation of these groups in arrest data, providing a visual narrative that draws attention to these disparities and their implications for public policy and social justice.


***3. Arrest by Geographics***
<img width="960" height="703" alt="image" src="https://github.com/user-attachments/assets/bbed1ca0-1f7a-4904-921f-86c3a213018e" />

 
**Data Source and Preparation**
--

In this dashboard, columns like OFNS_DESC, ARREST_BORO and ARRESTED_PRECINCT were used as critical variables for analysis, and we use ARRESTED_KEY as unique identifier. Then we applied aggregation to count unique arrests number by precinct and offense type. After filtering, the focus is narrowed to the top 5 offenses per jurisdiction based on the number of arrests. For geographical analysis, latitude and longitude fields were used to map arrest locations by boroughs. This preparation streamlined the data for both bar charts and geospatial visualizations.
Methods and Decisions
Speaking of the method, we grouped the data by borough, precinct and offense type and demonstrated the data in a combination of map and bar chart, capturing both geospatial trends and detailed offense categories by precinct. The geospatial distribution of arrests is mapped to show arrest hotspots in specific boroughs, which helps to identify patterns of crime distribution in the context of borough governance. At the same time, horizontal bars provide details of the highest number of crimes in each jurisdiction, and the length of the bars facilitates comparisons. To avoid information overload while emphasizing meaningful trends, we selected top precincts and offenses, making this dashboard simple for non-technical stakeholders to support quick decision-making.
Description
In this dashboard, the boroughs of Manhattan, Brooklyn, and the Bronx had the highest concentration of arrests, with specific precincts such as 14, 75, and 44 having the highest number of arrests. The most common offenses in these records include “Petit Larceny,” “Assault 3 and Related Offenses,” and “Dangerous Drugs,” with slight variations across jurisdictions. Because arrest patterns vary from precinct to precinct, distinct clusters can be seen on the map. Specifically, popular precincts (e.g., Precinct 14 located in Manhattan) accounted for a major share of total arrests in their respective boroughs. While the Manhattan and Brooklyn precincts dominate in terms of total arrests, the map clearly shows the distribution of law enforcement activity by borough. Arrests in Staten Island were much lower but concentrated in its northeastern portion, reflecting the area's lower population density and likely lower number of reported crimes.

 
**Key Findings**
--
- The arrest rate of NYC is 2,060 per 100,000 residents, in which Bronx experienced the highest arrest cases although it was the third-most populated region. Meanwhile, Queen has the second-highest population but the lowest offense rate.
- Assault 3, Petit Larceny, and Felony Assault are the top 3 offenses leading to arrests. 
- Manhattan’s 14th precinct records the highest arrest number, indicating a concentration of criminal activities in its jurisdiction.
- Arrest data demonstrates stark demographic disparities, with Black and Hispanic men being disproportionately arrested compared to other racial groups.
- There are visible seasonal trends when May is recorded as the highest number of arrests, which could be related to increased tourism, and February is as the lowest.

**Conclusion**
--
The analysis and visualization of the NYPD Arrests Dataset (2023) by Tableau highlighted the patterns and disparities in arrests across NYC. The estimated arrest rate (2,060 per 100,000 residents) illustrates the urgent need to regulate law policy and improve public safety. The key findings reveal considerable regional and demographic disparities, with the Bronx suffering the highest arrest numbers, and Black and Hispanic men made up 67.7% of the total arrests. 
The dense distribution of arrests in Manhattan’s 14th precinct and the seasonal peak arrest rate in May underscore the significance of efficient resource allocation by law enforcement to address localized and temporal crime trends. The correlation of offenses such as Assault 3, Petit Larceny, and Felony Assault suggests a requirement for crime prevention strategies to mitigate these common issues.
Through the application of Tableau visualization, this project demonstrates the ability of data analysis tools in analyzing various dimensions of the dataset, fostering a data-driven approach to tackling urban crime. By understanding the trends and disparities, policymakers and law enforcement agencies can have better strategic plans to ensure safety, equity, and justice for all residents of New York City.

 
**References**
--
- City of New York. (2023). Welcome to NYC.gov. NYC.gov. https://www.nyc.gov
- New York Police Department. (2023). NYPD Member of Service (MOS) Demographics. NYC.gov. https://www.nyc.gov/site/ccrb/policy/data-transparency-initiative-mos.page
- U.S. Census Bureau. (2023). QuickFacts: New York City, New York. Census.gov. https://www.census.gov/quickfacts/fact/table/newyorkcitynewyork/PST045223
- NYC Open Data. (2023). NYPD Arrests Data 2023. NYC Open Data. https://data.cityofnewyork.us/Public-Safety/NYPD-Arrest-Data-Year-to-Date-/uip8-fykc/about_data
- Stephen Bilkis & Associates. (n.d.). NY Penal Law § 120.00: Assault in the third Degree. Stephen Bilkis & Associates. https://criminaldefense.1800nynylaw.com/new-york-penal-code-120-00-assault-in-the-third-degree.html


