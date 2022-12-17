# To Run Project
* Clone git repository
* On command line execute: `docker-compose build`
* Then: `docker-compose up`
* After docker container is finished, it will create an `output folder` in the project folder.
* File to Open: `./output/baseball.html`

# Introduction

* The goal of the project is to predict whether the home team will win a baseball game based on various factors such as team statistics, player performances, and game conditions.
* The project uses a supervised learning approach, where a training dataset consisting of past baseball games is used to train a machine learning model to make predictions on new, unseen games.
* The model is trained using various algorithms such as linear regression, decision trees, and support vector machines.
* The performance of the model is evaluated using metrics such as accuracy, precision, and recall.
* The model is then fine-tuned using techniques such as feature selection and hyperparameter optimization to improve its performance.
* The final model is used to make predictions on future games and the results are compared to the actual outcomes to determine the effectiveness of the model.

# Why Baseball Prediction?

There are several reasons why this project may be valuable or interesting:

* **Sports betting**: Predicting the outcome of games could be useful for individuals who are interested in placing bets on sports.
* **Team management**: A team manager or coach might be interested in understanding the factors that contribute to wins and losses in order to make more informed decisions about strategies and player selection.
* **Fan interest**: Fans of baseball might simply be interested in predicting the outcomes of games for fun, or as a way of engaging with the sport.
* **Data analysis**: The process of collecting and analyzing data on baseball games could be seen as an interesting exercise in and of itself, regardless of the specific goal of the project.

# Dataset

[Link for Dataset](https://teaching.mrsharky.com/data/baseball.sql.tar.gz)
* The data for this project comes from a database called `baseball.sql`, which contains batting, pitching, and fielding statistics for teams.
* The target variable for the project is whether the home team wins `Home_Team_Wins` the game, which is represented in the data as the `win` column in the `team_pitching_counts` table.
* There are three main tables in the database: `team_pitching_counts`, `team_batting_counts`, and `game`. These tables contain information about the teams' pitching and batting counts, as well as details about the games themselves.
* `Mistake`: The `boxscore` table was originally intended to be used as the source of information about the winners of the games, but it was found to contain incorrect information. Therefore, the `win` column from the `team_pitching_counts` table was used instead.
