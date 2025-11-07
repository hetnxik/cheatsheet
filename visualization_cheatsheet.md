# Data Visualization Cheat Sheet

## Matplotlib Basics

```python
import matplotlib.pyplot as plt

# Basic line plot
plt.figure(figsize=(10, 6))
plt.plot(x, y, label='Data', color='blue', linewidth=2)
plt.xlabel('X Axis')
plt.ylabel('Y Axis')
plt.title('Line Plot')
plt.legend()
plt.grid(True, alpha=0.3)
plt.show()
```

**Reasoning:** Set `figsize` for readability, use `label` for legend, `grid` for easier value reading. Always label axes and add title for context.

---

## Bar Charts

![Bar Chart Example](images/bar_dark.png)

```python
# Vertical bar chart
categories = ['A', 'B', 'C', 'D']
values = [23, 45, 56, 78]

plt.figure(figsize=(10, 6))
plt.bar(categories, values, color='steelblue', edgecolor='black')
plt.xlabel('Categories')
plt.ylabel('Values')
plt.title('Bar Chart')
plt.show()

# Horizontal bar chart
plt.barh(categories, values, color='coral')

# Grouped bar chart
import numpy as np
x = np.arange(len(categories))
width = 0.35

plt.bar(x - width/2, values1, width, label='Group 1')
plt.bar(x + width/2, values2, width, label='Group 2')
plt.xticks(x, categories)
plt.legend()
```

**Reasoning:** Use vertical bars for time-based or sequential data, horizontal bars for long category names. Use grouped bars to compare multiple series across categories. Add `edgecolor` for clarity.

---

## Line Charts

![Line Chart Example](images/line_dark.png)

```python
# Single line
plt.figure(figsize=(12, 6))
plt.plot(dates, values, marker='o', linestyle='-', linewidth=2)
plt.xlabel('Date')
plt.ylabel('Value')
plt.title('Time Series')
plt.xticks(rotation=45)
plt.tight_layout()

# Multiple lines
plt.plot(dates, series1, label='Series 1', marker='o')
plt.plot(dates, series2, label='Series 2', marker='s')
plt.legend()

# Styling
plt.style.use('seaborn-v0_8-darkgrid')
```

**Reasoning:** Line charts show trends over time. Add markers for sparse data points, use `xticks(rotation=45)` for date labels, `tight_layout()` to prevent label cutoff. Multiple lines enable comparison.

---

## Scatter Plots

![Scatter Plot Example](images/scatter_dark.png)

```python
# Basic scatter
plt.figure(figsize=(10, 8))
plt.scatter(x, y, alpha=0.6, s=50, c='blue', edgecolors='black')
plt.xlabel('X Variable')
plt.ylabel('Y Variable')
plt.title('Scatter Plot')

# Color-coded scatter
plt.scatter(x, y, c=z, cmap='viridis', s=100, alpha=0.7)
plt.colorbar(label='Z Value')

# Size-coded scatter
sizes = df['value'] * 100
plt.scatter(x, y, s=sizes, alpha=0.5)
```

**Reasoning:** Scatter plots reveal relationships between variables. Use `alpha` for overlapping points, `c` parameter for 3rd dimension, `s` for 4th dimension (bubble chart). Add `colorbar()` when using color mapping.

---

## Histograms

```python
# Basic histogram
plt.figure(figsize=(10, 6))
plt.hist(data, bins=30, color='skyblue', edgecolor='black', alpha=0.7)
plt.xlabel('Value')
plt.ylabel('Frequency')
plt.title('Distribution')

# Multiple histograms
plt.hist(data1, bins=30, alpha=0.5, label='Group 1')
plt.hist(data2, bins=30, alpha=0.5, label='Group 2')
plt.legend()

# Density plot
plt.hist(data, bins=30, density=True, alpha=0.7)
```

**Reasoning:** Histograms show data distribution. Choose bins=30-50 for large datasets, 10-20 for small. Use `density=True` for probability density, useful for comparing distributions with different sample sizes.

---

## Box Plots

![Box Plot Example](images/box_dark.png)

```python
# Single box plot
plt.figure(figsize=(8, 6))
plt.boxplot(data, vert=True, patch_artist=True)
plt.ylabel('Value')
plt.title('Box Plot')

# Multiple box plots
data_list = [group1, group2, group3]
plt.boxplot(data_list, labels=['A', 'B', 'C'], patch_artist=True)

# Horizontal box plot
plt.boxplot(data, vert=False)
```

**Reasoning:** Box plots show median, quartiles, and outliers. Useful for comparing distributions across groups and identifying outliers. `patch_artist=True` enables color filling.

---

## Heatmaps

![Heatmap Example](images/heatmap_dark.png)

```python
import seaborn as sns

# Basic heatmap
plt.figure(figsize=(12, 8))
sns.heatmap(data, annot=True, fmt='.2f', cmap='coolwarm', 
            linewidths=0.5, cbar_kws={'label': 'Value'})
plt.title('Heatmap')

# Correlation heatmap
corr = df.corr()
sns.heatmap(corr, annot=True, cmap='RdBu_r', center=0, 
            square=True, linewidths=1)
```

**Reasoning:** Heatmaps visualize matrix data. Use `annot=True` to show values, `cmap='coolwarm'` for diverging data, `center=0` for correlation matrices. Essential for finding patterns in multi-dimensional data.

---

## Subplots

```python
# Create grid
fig, axes = plt.subplots(2, 2, figsize=(12, 10))

# Plot in each subplot
axes[0, 0].plot(x, y1)
axes[0, 0].set_title('Plot 1')

axes[0, 1].scatter(x, y2)
axes[0, 1].set_title('Plot 2')

axes[1, 0].bar(categories, values)
axes[1, 0].set_title('Plot 3')

axes[1, 1].hist(data)
axes[1, 1].set_title('Plot 4')

plt.tight_layout()
plt.show()
```

**Reasoning:** Subplots enable multi-chart dashboards. Use `tight_layout()` to prevent overlap. Access subplots via indexing: `axes[row, col]`. Useful for before/after comparisons or showing related metrics.

---

## Plotly Interactive Charts

```python
import plotly.express as px
import plotly.graph_objects as go

# Interactive scatter
fig = px.scatter(df, x='col1', y='col2', color='category',
                 size='value', hover_data=['name'],
                 title='Interactive Scatter')
fig.show()

# Interactive line
fig = px.line(df, x='date', y='value', color='category',
              title='Time Series')
fig.show()

# Custom interactive plot
fig = go.Figure()
fig.add_trace(go.Scatter(x=x, y=y, mode='lines+markers',
                          name='Series 1'))
fig.update_layout(title='Custom Plot', xaxis_title='X',
                  yaxis_title='Y')
fig.show()
```

**Reasoning:** Use Plotly for dashboards and presentations requiring interactivity. Hover tooltips, zoom, and pan enhance data exploration. `hover_data` parameter adds context without cluttering the plot.

---

## Seaborn Statistical Plots

```python
import seaborn as sns

# Pair plot (all combinations)
sns.pairplot(df, hue='category')

# Violin plot
plt.figure(figsize=(10, 6))
sns.violinplot(x='category', y='value', data=df)

# Distribution plot
sns.histplot(data=df, x='value', hue='category', kde=True)

# Regression plot
sns.regplot(x='x', y='y', data=df)

# Count plot
sns.countplot(x='category', data=df)
```

**Reasoning:** Seaborn specializes in statistical visualizations. Use `pairplot()` for exploratory analysis of all variable relationships. `violinplot()` combines box plot with distribution. `hue` parameter adds categorical coloring.

