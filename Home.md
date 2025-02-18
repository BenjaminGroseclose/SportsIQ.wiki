# SportsIQ

A web and mobile application that allows users view sports data, manipulate rankings with personal preferences, contribute to global ranks in various categories, and view machine learning predictions. There is a vast amount of sports data, this application aims to help users understand through simplifying how it is displayed.

Potential Inspiration: [Gridiron AI](https://gridironai.com/football/)

## Features

### Personal Rankings
Given the users are on some sort of stats page users can adjust the rankings of the list by "weighting" different categories to match their preference. For example, a user might weight touchdowns higher than rushing yards, they would be able to adjust the ranking by giving the touchdown category a weight of 1.5, thus adjusting this ranking so that players with more touchdowns appear at the top of the list. This will ideally allow players to create personalize ranking lists. 

Bonus:
- Can create dynamic graphs based on the respective columns on the X / Y column with a specific dataset
- Ranking should be sharable to friends.

### Global Ranking
Users will be able to provide their input into a "global" ranking system. When users land on the global rankings page they will be presented with the current rankings (at the start we can take from a generic list) which they can view. Additionally they are allowed to provide their own opinions. They do this by being presented with 3 players (that are of similar rank and same position) and rank them 1 - 3. This results are saved to our NoSQL DB where we can use to infer later rankings. 

Notes: 
- Do we need to account for "troll" answers?
- How much should one ranking affect the total?
- ELO system

### Fantasy League Rankings

Users can upload their fantasy league (all teams and rosters) and then ranking each teams roster based on our global ranking system. This could even be broken down my positions (QB, RB, WR, etc). Users can enter possible fantasy trades and compare if the offers are similar in value. 

Players should be searchable (with auto complete) so that it is easier for people to find the players. List should *not* filter instead should "jump" you to their location in the list.

Notes:
- Utilize Machine Learning model results as well as Global Rankings from users.

### Machine Learning

A user can use our SportsIQ "AI" to answer certain questions with our various Machine Learning models. Some of the questions they can answer is:

- Game Result Predictions: Given an upcoming game predict who is most likely to win. 
- League of Legends Game Predictor: As you load into a game, be able to check what your chances of winning the game is.
- Free Agency Salary Predictor: Predict the salary of free agency in various sports.
- NFL Draft Predictor: Attempt to predict the correct order of the draft, what teams will take what players. 2025 Draft is scheduled for mid April
- Fantasy Sports Draft Suggestions: Give suggestions on the best players at various positions in fantasy sports
- Fantasy Sports Lineup Suggestions: Given a set of players and a line-up provide the best in slot players for that user. 
- Cluster players into categories based on their stats (Clustering ML, kMean, kMode etc)
   - Clusters could be Shooter, Star, Big Man, etc

*These are dependent upon getting data for the models*

Bonus: Track "success" rate. For example did our game result prediction come true. If so track that information.

## Technical Details

Standard stacked architecture with a Frontend (Web / Mobile), Backend (API), NoSQL MongoDB

Programming Languages
- Frontend: Angular
- Backend: Kotlin (Spring Boot)
- Machine Learning Models: Python + TensorFlow

Hosted in Azure Container Apps, with a GitHub Action pipeline to release whenever a release is created in GitHub

Sports Data is collected with various sources, listed below:
- [NBA](https://www.kaggle.com/datasets/vivovinco/2023-2024-nba-player-stats/data)
- [NFL](https://www.kaggle.com/competitions/nfl-big-data-bowl-2025)
- [MLB](https://www.kaggle.com/datasets/vivovinco/2023-mlb-player-stats)
- [League of Legends](https://developer.riotgames.com/apis)
- Others?

Data is then import into a MongoDB database where it can be retrieved by the backend API, except for the Riot API data where data will be fetched in real time.

*Might need to investigate to get more recent data for these sources.*

