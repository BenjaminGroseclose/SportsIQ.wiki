# SportsIQ

A web and mobile application that allows users view sports data, manipulate rankings with personal preferences, contribute to global ranks in various categories, and view machine learning predictions. There is a vast amount of sports data, this application aims to help users understand through simplifying how it is displayed.

Potential Inspiration: [Gridiron AI](https://gridironai.com/football/)

## Features

### Personal Rankings
Given the users are on some sort of stats page users can adjust the rankings of the list by "weighting" different categories to match their preference. For example, a user might weight touchdowns higher than rushing yards, they would be able to adjust the ranking by giving the touchdown category a weight of 1.5, thus adjusting this ranking so that players with more touchdowns appear at the top of the list. This will ideally allow players to create personalize ranking lists. 

Bonus: Ranking should be sharable to friends.

### Global Ranking
Users will be able to provide their input into a "global" ranking system. When users land on the global rankings page they will be presented with the current rankings (at the start we can take from a generic list) which they can view. Additionally they are allowed to provide their own opinions. They do this by being presented with 3 players (that are of similar rank and same position) and rank them 1 - 3. This results are saved to our NoSQL DB where we can use to infer later rankings. 

Notes: 
- Do we need to account for "troll" answers?
- How much should one ranking affect the total?
- ELO system?

### Machine Learning

## Technical Details

Standard stacked architecture with a Frontend (Web / Mobile), Backend (API), NoSQL DB (DB TBD).

Programming Languages
- Frontend:  Angular or React
- Backend: Python or C#

Hosted in Azure Container Apps, with a Github Action pipeline to release whenever a release is created in Github

Sports Data is collected with various sources, listed below:
- [NBA](https://www.kaggle.com/datasets/vivovinco/2023-2024-nba-player-stats/data)
- [NFL](https://www.kaggle.com/competitions/nfl-big-data-bowl-2025)
- [MLB](https://www.kaggle.com/datasets/vivovinco/2023-mlb-player-stats)
- [League of Legends](https://developer.riotgames.com/apis)
- Others?

*Might need to investigate to get more recent data for these sources.*

