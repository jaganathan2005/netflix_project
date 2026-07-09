Netflix Content Analytics Dashboard
An interactive Power BI dashboard that analyzes Netflix's content library — movies and TV shows — by release year, genre, rating, and country.

File
netflix_dashboard.pbix — Power BI report file
Dashboard Overview
The dashboard is built on a single report page with a KPI summary header and five visuals:

KPI Cards

Total Titles
Total Ratings
Total Genres
Start Date
End Date
Location
Charts

Visual	Type	Insight
Total Movies and TV Shows by Release Year	Area Chart	Content growth trend over time
Genres by Total Titles	Clustered Bar Chart	Most common genres in the catalog
TV Shows and Movies	Donut Chart	Content type split
Ratings by Total Titles	Bar Chart	Distribution of content across age ratings
Top 10 Countries by Movies and TV Shows	Treemap	Countries producing the most content
Data
Based on a cleaned Netflix titles dataset (8,000+ records), with missing values, duplicates, and formatting inconsistencies handled before loading into the report.

Tools Used
Power BI Desktop (data modeling, DAX, visuals)
How to Use
Open netflix_dashboard.pbix in Power BI Desktop.
Use the visuals to explore content trends by year, genre, rating, and country.
Click on any chart element to cross-filter the rest of the page.
Author
S. Jaganathan
