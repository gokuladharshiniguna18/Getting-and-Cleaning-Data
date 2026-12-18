# CodeBook

## Variables
- `subject` - 1 to 30, person who did the activity
- `activity` - WALKING, WALKING_UPSTAIRS, WALKING_DOWNSTAIRS, SITTING, STANDING, LAYING
- Other 66 variables - Average of mean() and std() measurements from accelerometer and gyroscope. Eg: TimeBodyAccelerometerMean-X, TimeBodyAccelerometerSTD-X etc.

## Steps
1. Merged train and test data
2. Kept only mean and std columns
3. Replaced activity code with activity name
4. Renamed variables descriptively
5. Grouped by subject and activity and took mean

## Final Data
180 rows (30 subjects x 6 activities) and 68 columns
