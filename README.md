# Subdivision-Regulations-Peer-Communities  


Finding peer communities for Pegram, Tennessee for the purpose of comparing subdivision regulations.

*Data Prep*  

Data is gathered from the internal Census database, directly from the Census TIGER FTP, and directly from the Census LEHD FTP. The only source that takes extra prep is the LODES data as the LODES 8 crosswalk is used to group origin-destination jobs by place and county.  

*Cluster and Nearest Peer Analysis*  

Variables for all Census places (except CDPs) in Tennessee are assembled.  

| Variable    | Description | Source |
| -------- | ------- | ------- |
| AVGHHSIZE        | Average Household Size                               | 2020-2024 ACS 5      |
| TENUREOWN_P      | Percentage of Household with Tenure as "Own"         | 2020-2024 ACS 5      |
| TENURERENT_P     | Percentage of Household with Tenure as "Own"         | 2020-2024 ACS 5      |
| AGEU18_P         | Percentage of Population Aged 18 and Under           | 2020-2024 ACS 5      |
| AGE65UP_P        | Percentage of Population Aged 65 and Over            | 2020-2024 ACS 5      |
| POP_25           | Population in 2025                                   | 2025 PEP             |
| POP_20           | Population in 2020                                   | 2020 PL              |
| ALAND_SQAC       | Land Area in Square Acres                            | 2020 TIGER           |
| POPDENS_25       | Population per Square Acre                           | 2025 PEP, 2020 TIGER |
| GROWTHRATE_5YR   | Population Growth Rate 2020-2025                     | 2025 PEP, 2020 TIGER |
| STRUCTUREAGE_MED | Median Age of Residential Structures                 | 2020-2024 ACS 5      |
| HHINCOME_MED     | Median Household Income                              | 2020-2024 ACS 5      |
| HOMEVALUE_MED    | Median Home Value, Occupied Households               | 2020-2024 ACS 5      |
| JOBS_XCOUNTY_P   | Percent of place job holders commuting out-of-county | 2024 LEHD LODES 8    |
| JOBS_XPLACE _P   | Percent of place job holders commuting out-of-place  | 2024 LEHD LODES 8    |

First the correlation between variables is examined in order to remove accidental double-factoring. Findings show that tenure own and rent are highly correlated (they are inverse so... could have seen that one coming), 2025 and 2020 population, as well as both population years with area of land. Choice to remove 2020 population, tenure rent, as well as area of land.  

**K Means Cluster Analysis**  

K-means clustering with these variables (standardized as how many standard deviations away from their mean rather than incomprable unit values) was evaluated using 1–30 clusters to identify an appropriate grouping of municipalities. Model performance was assessed using the elbow method (visually seeing how distortion decreases with the addition of another cluster) and silhouette scores.  

Evaluation Metrics  
| Metric | Description |
| -------- | ------- |
|Clusters                 |	Number of clusters specified in the K-means model.                                                                                             |
|Distortion               |	Sum of squared Euclidean distances between observations and their cluster centroids. Lower values indicate greater within-cluster similarity.  |
|Silhouette               |	Measure of within-cluster cohesion and between-cluster separation, ranging from -1 to 1. Higher values indicate more clearly defined clusters. |
|Distortion_Reduction     |	Absolute reduction in distortion relative to the preceding cluster count.                                                                      |
|Distortion_Reduction_Pct |	Percentage reduction in distortion relative to the preceding cluster count.                                                                    |  

Findings show that all silhouette scores are relatively low across the spectrum of numbers of clusters. This tells us that there's strong overlap between place clusters rather than naturally falling into distinct groups. This step is for a high level segmentation, so we're going to go with a more conservative number of clusters and then do a Euclidean distance measurement.

Elbow method and evaluation of silhouette scores show that 3 clusters is a big spot where distortion decreases, and then again at 8. We conduct a cluster stability analysis to evaluate how easily the same results are reproduced when n clusters are asserted. The Adjusted Rand Index (ARI) is used to measure this where a value of 1 indicates reproducibility and a value of 0 indicates something closer to random assignment. at 3 the value is 0.905, and at 8 it's 0.773. Going with 3.  

Now a Euclidean distance analysis is conducted within Pegram's cluster of approximately 200 TN places. The same variables used in the k means analysis are standardized in the same way and then the distance is calculated as the sum of the difference between the value of each variable for whatever municipality, minus the value for Pegram, squared. Smaller Euclidean distances indicate greater similarity to Pegram across all varaibles. As the variables are standardized, this isn't affected by different units. Then all of the municipalities besides Pegram are ranked, and the cumulative distance between the distances was calculated down the ranking to identify potential break-points for our ultimate peer list.  

There's a clear breakpoint around 3 and then 5 places. We will simply select 5 because that is an appropriate number for this analysis.  
1. Kingston Springs  
2. Powells Crossroads  
3. Wagauga  
4. Bean Station  
5. Ridgetop  

These are mapped in the mapping notebook.