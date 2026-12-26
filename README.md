# Shelter-Animals-Case-Study

## Introduction

Due to an agreement with the ASPCA and SAC, I cannot make my work public. However, I can describe the objective of this project and my contributions towards that goal.

## Objectives

The goal of this project was to impute animal shelter counts for months in which shelters did not report using machine learning. The data was provided by the SAC, which is a program of the ASPCA.

## Data Preparation

Since the data was not polished when it was provided to our team, a large degree of effort was put into cleaning the data and making it ready for machine learning. Firstly, we had two large subsets of the data that we had to  prepare to model for: partially reported (shelters that had reported animal counts in the past) and unreported (shelters that had not done so). Because of the nature of the data, we could not use a standard train-test split for modeling, nor could we use a randomized 5-fold cross validation. Instead, we divided the training and testing data using a method that essentially used shelter's missingness patterns and held out whole shelters for the test set to ensure we had the most optimal data to model on. Additionally, we used Monte Carlo 5-fold cross-validation instead of the standard randomized 5-fold method to try to make each fold training data most closely resembles the validation set.

## Preprocessing

We added numerous variables to the data, such as SVI score, median income, and population density. Also, we one-hot-encoded the categorical variables.

## My Model

I built a LightGBM model for the partial data that performed the best in terms of RMSE, R^2, and MAE. The R^2 came out to be 0.46, which is certainly not the greatest, but I am hopeful that it can be improved upon in the coming years. It is the best model for our class from since we received the data from the ASPCA and SAC. 
