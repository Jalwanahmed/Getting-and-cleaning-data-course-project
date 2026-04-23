# Code Book: Tidy Movement Data

This Code Book describes the data, variables, and transformations used to create the final tidy dataset.

## The Raw Data
The data was obtained from the "Human Activity Recognition Using Smartphones Data Set" which recorded the movements of 30 subjects using a Samsung Galaxy S II smartphone.

## Transformations Performed
The script `run_analysis.R` performed the following cleaning steps:
1. **Merged** the training and test sets to create one dataset.
2. **Extracted** only the measurements on the mean and standard deviation for each measurement.
3. **Applied** descriptive activity names to replace the numeric activity codes.
4. **Labeled** the dataset with descriptive variable names (e.g., replacing abbreviations like 'Acc' with 'Accelerometer' and 't' with 'Time').
5. **Created** a second, independent tidy dataset with the average of each variable for each activity and each subject.

## Variables in tidy_data.txt
* **subject**: The ID of the test subject (1 to 30).
* **activity**: The type of activity performed (WALKING, WALKING_UPSTAIRS, WALKING_DOWNSTAIRS, SITTING, STANDING, LAYING).
* **Measurements**: All other columns represent the **mean value** of the original feature's mean and standard deviation. 
    * Prefix **Time** indicates time-domain signals.
    * Prefix **Frequency** indicates frequency-domain signals.
    * **Accelerometer** indicates data from the accelerometer sensor.
    * **Gyroscope** indicates data from the gyroscope sensor.
    * **Magnitude** indicates the calculated magnitude of these signals.