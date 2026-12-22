# CodeBook for Getting and Cleaning Data Course Project

## Data Source
UCI HAR Dataset - Human Activity Recognition Using Smartphones

## tidy_data.txt
180 rows x 68 columns
180 = 30 subjects x 6 activities

## Variables
- subject: ID of person, 1 to 30
- activity: WALKING, WALKING_UPSTAIRS, WALKING_DOWNSTAIRS, SITTING, STANDING, LAYING
- Other 66 variables: Average of mean and std measurements for Time and Frequency domain signals from Accelerometer and Gyroscope. Example: TimeBodyAccelerometerMeanX
- All values are averages grouped by subject and activity.