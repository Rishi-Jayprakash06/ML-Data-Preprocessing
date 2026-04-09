# ML Data Preprocessing - Titanic Dataset

## Steps Performed
1. Loaded dataset
2. Explored data using info() and describe()
3. Handled missing values
  3.1 Age → filled with median
  3.2 Embarked → filled with mode
  3.3 Cabin → dropped
4. Dropped unnecessary columns (Name, Ticket, PassengerId)
5. Encoded categorical features (Sex, Embarked)
6. Standardized numerical features
7. Visualized outliers using boxplots
8. Removed outliers using IQR method

## Files
1. data/raw_dataset.csv → original dataset
2. data/cleaned_data.csv → cleaned dataset
3. notebook/preprocessing.ipynb → full code

## Tools Used
1. Python
2. Pandas
3. NumPy
4. Scikit-learn
5. Matplotlib
6. Seaborn