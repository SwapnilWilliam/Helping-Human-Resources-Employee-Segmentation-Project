# Helping Human Resources – Employee Segmentation Project

> Project Description

A service-based company successfully delivered a highly complex IT project and, as a token of appreciation, the management decided to reward the team with non-monetary incentives. However, each team member expressed different preferences — some wanted shopping coupons and theatre tickets, while others preferred travel or holiday coupons.

To resolve this, the HR department conducted a survey where employees rated their interest in various entertainment and leisure activities. As data scientists, our task was to analyze this data and identify distinct employee segments using clustering techniques. The segmentation helps HR design customized incentive programs that align with employee interests.

# Objectives

Explore and preprocess the survey data to identify patterns in employee leisure preferences.

Perform clustering analysis to segment employees into meaningful groups.

Provide actionable insights for HR to design targeted non-monetary reward programs.

Answer specific exploratory and clustering-related questions included in the assignment notebook.

# Technologies used 
numpy - version 2.2.6
pandas - version 2.3.0
matplotlib - version 3.10.3
seaborn - version 0.13.2
sklearn - version 1.7.0
scipy - version 1.15.3 

# Key Steps in the Analysis

1. Data Exploration & Visualization

Checked scale differences across survey variables using boxplots.

Identified patterns and anomalies in employee preferences.

2. Preprocessing

Standardized features to handle differences in scale.

Applied statistical tests (Hopkins statistic) to verify cluster tendency.

3. Clustering

Implemented KMeans clustering with 3 clusters.

Compared segments to highlight key behavioral differences.

4. Insights

Differentiated between clusters based on employee interest levels in shopping, travel, and entertainment.

Identified one segment showing little to no interest in any leisure activity.

#  Conclusion & Insights

The clustering analysis revealed distinct employee segments:

1. Segment 0 – Employees preferring shopping and entertainment rewards such as coupons and theatre tickets.

2. Segment 1 – Employees showing stronger interest in travel and holiday incentives, valuing experiences over material benefits.

3. Segment 2 – Employees with low interest in leisure activities overall, indicating HR may need alternative recognition strategies.

By tailoring incentives according to these clusters, HR can ensure higher employee satisfaction and more effective appreciation programs.