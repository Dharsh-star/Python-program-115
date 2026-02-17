# Python-program-115
EXERCISES TO PERFORM DATA CLEANING (SAME FORMAT OF DATE AND CATEGORICALDATA, OUTLIER, NORMALIZATION, DUPLICATE VALUES AND MISSING VALUES) OPERATIONSUSING DATA FRAMES.
Pip install pandasPip instal numpyimport pandas as pdimport numpy as npfrom sklearn.preprocessing
import MinMaxScalerdf = pd.DataFrame({'Date': ['2023-01-01', '02-01-2023', 'Invalid'],'Category': ['Apple', 'apple', 'Banana'],'Value': [10, 1500, 20],'Missing': [1, np.nan, 3]})
print("Original Data:\n", df)df.drop_duplicates(inplace=True)
df['Missing'] = df['Missing'].fillna(df['Missing'].mean())
df['Date'] = pd.to_datetime(df['Date'], errors='coerce')df['Date'] = df['Date'].ffill()df['Category'] = df['Category'].str.lower()df['Value'] = df['Value'].clip(upper=100)scaler = MinMaxScaler()df['Value_norm'] = scaler.fit_transform(df[['Value']])
print("\nCleaned Data:\n", df)

Output:Original Data:Date Category Value Missing0 2023-01-01 Apple 10 1.01 02-01-2023 apple 1500 NaN2 Invalid Banana 20 3.0Cleaned Data:Date Category Value Missing Value_norm0 2023-01-01 apple 10 1.0 0.0000001 2023-01-01 apple 100 2.0 1.0000002 2023-01-01 banana 20 3.0 0.111111
