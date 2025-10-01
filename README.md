# cinematic-deep-dive
Repo to house the data and power bi reports in my case study of analyzing OTT platform performance

## Dataset

Netflix Dataset - [source data](./data/Netflix_dataset.xlsx)

## Problem Statement

Analyzing the different factors influencing Movie/Show ratings and votes like:
 - age certifications
 - runtime
 - number of movies produced in the year

## Objectives & Findings
|Objective|Findings|
|---------|--------|
|Highest number of movies produced in which year(since 2010)?|2018|
|Highest number of shows produced in which year(since 2010)?|2018|
|Most movies/shows produced under which age certification? |TV-MA|
|Is Rating*Votes affected by Age Certification?|Yes - Most of votings*ratings gained by R-rated movies|
|Does Age Certifaction have a relation with Runtime(hours)|Yes - PG-13 rated movies have highest avg runtime|
|Does runtime affect ratings and votes?| Yes - ratings*votes peaks around 169 minutes|

## Visualization:

Power BI report link - [Power BI link](./analysis/Report.pbix)

### KPI cards:

![cards](./visuals/DescCard_TitleCard.png)

### Movies and Shows production (post-2010):

![Movies/Shows production post 2010](./visuals/MoviesAndShowsPost2010.png)

![Most movies/shows produced under age cert](./visuals/MovieShowPerAgeCert.png)

### Ratings*Votes Stats:

![AgeCert_Runtime(hrs)_Ratings*Votes](./visuals/totalRatingsXVotes_AvgRuntimeHrs_AgeCert.png)

![AvgRatings per Runtime](./visuals/Runtime_Ratings.png)

### Full Dashboard View

![full dashboard view](./visuals/FullDashboardCDD.png)

