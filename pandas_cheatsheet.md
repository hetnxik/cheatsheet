# Pandas Cheat Sheet

## Reading Data

```python
import pandas as pd

# CSV
df = pd.read_csv('file.csv')
df = pd.read_csv('file.csv', sep=';', encoding='utf-8')

# Excel
df = pd.read_excel('file.xlsx', sheet_name='Sheet1')

# SQL
import sqlite3
conn = sqlite3.connect('database.db')
df = pd.read_sql('SELECT * FROM table', conn)

# JSON
df = pd.read_json('file.json')
```

**Reasoning:** Choose reader based on source format. Specify `sep` for non-comma delimiters, `encoding` for special characters, and `sheet_name` for specific Excel sheets.

---

## Quick Data Inspection

```python
df.head()           # First 5 rows
df.tail(10)         # Last 10 rows
df.shape            # (rows, columns)
df.info()           # Column types and non-null counts
df.describe()       # Statistical summary
df.columns          # Column names
df.dtypes           # Data types
df.nunique()        # Unique values per column
```

**Reasoning:** Always start with `info()` and `describe()` to understand data structure, types, and missing values before analysis.

---

## Selecting Data

```python
# Single column
df['column_name']
df.column_name

# Multiple columns
df[['col1', 'col2', 'col3']]

# By position (iloc)
df.iloc[0]          # First row
df.iloc[0:5]        # First 5 rows
df.iloc[:, 0:3]     # All rows, first 3 columns

# By label (loc)
df.loc[0:5, 'col1':'col3']

# Conditional selection
df[df['age'] > 30]
df[(df['age'] > 30) & (df['city'] == 'NYC')]
df[df['name'].isin(['Alice', 'Bob'])]
```

**Reasoning:** Use `[]` for column selection, `iloc` for position-based indexing, `loc` for label-based indexing. Combine conditions with `&` (and) or `|` (or), always use parentheses.

---

## Handling Missing Data

```python
# Check for missing values
df.isnull().sum()
df.isna().sum()

# Drop missing values
df.dropna()                    # Drop rows with any NaN
df.dropna(subset=['col1'])     # Drop rows where col1 is NaN
df.dropna(axis=1)              # Drop columns with any NaN

# Fill missing values
df.fillna(0)                   # Fill with constant
df.fillna(df.mean())           # Fill with mean
df.fillna(method='ffill')      # Forward fill
df.fillna(method='bfill')      # Backward fill
df['col'].fillna(df['col'].median(), inplace=True)
```

**Reasoning:** Use `dropna()` when missing data is minimal (<5%). Use `fillna()` with mean/median for numeric data, forward/backward fill for time series. Always check impact on data distribution.

---

## Data Transformation

```python
# Add/modify columns
df['new_col'] = df['col1'] + df['col2']
df['category'] = df['value'].apply(lambda x: 'high' if x > 50 else 'low')

# Map values
df['gender'] = df['gender'].map({'M': 'Male', 'F': 'Female'})

# Apply function
df['processed'] = df['text'].apply(str.lower)

# Rename columns
df.rename(columns={'old': 'new'}, inplace=True)

# Change data types
df['date'] = pd.to_datetime(df['date'])
df['price'] = df['price'].astype(float)
```

**Reasoning:** Use `apply()` for row-wise operations, `map()` for simple value replacements. Always convert date strings to datetime for proper time-based operations.

---

## Grouping and Aggregation

```python
# Group by single column
df.groupby('category')['sales'].sum()
df.groupby('category')['sales'].mean()

# Group by multiple columns
df.groupby(['category', 'region'])['sales'].sum()

# Multiple aggregations
df.groupby('category').agg({
    'sales': ['sum', 'mean', 'count'],
    'profit': 'sum'
})

# Custom aggregations
df.groupby('category').agg({
    'sales': lambda x: x.max() - x.min()
})
```

**Reasoning:** Use `groupby()` for category-wise analysis. Combine with `agg()` for multiple metrics simultaneously, improving performance over separate operations.

---

## Sorting and Ranking

```python
# Sort by values
df.sort_values('age')                        # Ascending
df.sort_values('age', ascending=False)       # Descending
df.sort_values(['city', 'age'])              # Multiple columns

# Sort by index
df.sort_index()

# Ranking
df['rank'] = df['score'].rank(ascending=False)
df['percentile'] = df['score'].rank(pct=True)
```

**Reasoning:** Use `sort_values()` before visualizations to ensure logical order. Use `rank()` to identify top/bottom performers or create percentile-based categories.

---

## Merging and Joining

```python
# Concatenate
pd.concat([df1, df2])                    # Vertical stack
pd.concat([df1, df2], axis=1)            # Horizontal stack

# Merge (SQL-like joins)
pd.merge(df1, df2, on='id')              # Inner join
pd.merge(df1, df2, on='id', how='left')  # Left join
pd.merge(df1, df2, on='id', how='outer') # Outer join

# Merge on index
df1.join(df2)
```

**Reasoning:** Use `concat()` for stacking similar structures. Use `merge()` for database-style joins. Specify `how='left'` to keep all records from main table, `inner` for only matching records.

---

## Pivot Tables

```python
# Basic pivot
pivot = df.pivot_table(
    values='sales',
    index='region',
    columns='category',
    aggfunc='sum'
)

# Multiple aggregations
pivot = df.pivot_table(
    values='sales',
    index='region',
    columns='category',
    aggfunc=['sum', 'mean'],
    fill_value=0
)
```

**Reasoning:** Pivot tables transform long data to wide format for analysis. Use `fill_value=0` to replace NaN with zeros. Essential for cross-tabulation and multi-dimensional analysis.

---

## String Operations

```python
# Case conversion
df['text'].str.lower()
df['text'].str.upper()

# Contains
df[df['text'].str.contains('keyword')]

# Replace
df['text'].str.replace('old', 'new')

# Split
df['text'].str.split(',')
df[['first', 'last']] = df['name'].str.split(' ', expand=True)

# Strip whitespace
df['text'].str.strip()
```

**Reasoning:** Always use `.str` accessor for vectorized string operations (much faster than apply). Use `contains()` for filtering, `split()` with `expand=True` for creating new columns.

