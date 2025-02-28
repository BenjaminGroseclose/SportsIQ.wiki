# Learning to Rate

Each sport will have a "Learning to Rate" model that will define the initial rank of players for the ranking tab. 

The initial value can (and will change) base on user input throughtout the season, and then after the season is complete we can reset via the learning to rate model used in the prior season. 

## What is Learning to Rate

Learning to rate models are used to rank various "documents" with a score based on a provided "query" (Question) This is very common in search engines where users would ask a question and Google (for example) will rank websites that best answer that question. 

In my context the "documents" will be Players, and the "query" will be who is considered the "best" based on various statistical categories. I found a research paper that attempted something very similar except for NBA teams ([Paper Source](https://www.mdpi.com/2076-3417/10/17/5833))

## Technical Details

*via Google*

Learning to Rank (LTR)
LTR involves training models to predict the order of items. Libraries like RankLib and frameworks incorporating models like CatBoost, XGBoost, or LightGBM are used for LTR tasks.
