# Getting and Cleaning Data Course Project

This repository contains the R code and documentation for the "Getting and Cleaning Data" Coursera course project.

## Project Purpose
The purpose of this project is to demonstrate the ability to collect, work with, and clean a data set. The goal is to prepare a tidy data set that can be used for later analysis.

## Files Included
* **run_analysis.R**: The R script that performs the 5 steps of data cleaning as described in the assignment instructions.
* **tidy_data.txt**: The final summarized tidy data set containing the average of each variable for each activity and each subject.
* **CodeBook.md**: A code book that describes the variables, the data, and the transformations performed to clean up the data.

## How to use the script
1. Download and unzip the data from: http://archive.ics.uci.edu/ml/datasets/Human+Activity+Recognition+Using+Smartphones
2. Place the folder `UCI HAR Dataset` in your R working directory.
3. Run `source("run_analysis.R")` in RStudio.
4. The script will automatically generate the `tidy_data.txt` file in your directory.

