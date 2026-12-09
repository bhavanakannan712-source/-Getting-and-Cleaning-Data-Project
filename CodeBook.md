# CodeBook

## Data Source
Human Activity Recognition Using Smartphones Dataset

## Variables
- subject: ID of the subject (1 to 30)
- activity: Activity performed (WALKING, WALKING_UPSTAIRS, WALKING_DOWNSTAIRS, SITTING, STANDING, LAYING)
- Other variables: Average of mean and standard deviation measurements for each subject and activity

## Transformations
1. Training and test data were merged
2. Only mean() and std() measurements were extracted
3. Activity codes were replaced with descriptive activity names
4. Variable names were cleaned to be descriptive
5. Data was grouped by subject and activity, and averages were calculated
