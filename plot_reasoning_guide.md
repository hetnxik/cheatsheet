# Plot Selection & Reasoning Guide

## Decision Framework

### 1. What are you trying to show?

- **Distribution of single variable** → Histogram, Box Plot, Violin Plot
- **Relationship between two continuous variables** → Scatter Plot, Line Chart
- **Comparison across categories** → Bar Chart, Box Plot
- **Composition/parts of whole** → Stacked Bar, Pie Chart (use sparingly)
- **Trends over time** → Line Chart, Area Chart
- **Correlations across multiple variables** → Heatmap, Pair Plot

---

## When to Use Each Plot Type

### Bar Chart

![Bar Chart](images/bar_dark.png)

**Use when:**
- Comparing values across discrete categories
- Showing rankings or counts
- Categories are nominal (no inherent order) or ordinal

**Example scenarios:**
- Sales by product category
- Customer count by region
- Survey response counts by option

**Avoid when:**
- You have >15 categories (use horizontal bars or filtering)
- Data is continuous (use histogram instead)
- Showing trends over time (use line chart instead)

**Key reasoning:** Bar height allows precise visual comparison. Space between bars emphasizes discrete categories.

---

### Line Chart

![Line Chart](images/line_dark.png)

**Use when:**
- Showing trends over time
- Data points are sequential and connected
- Comparing multiple time series

**Example scenarios:**
- Stock prices over months
- Website traffic trends
- Temperature readings over days

**Avoid when:**
- Categories are not sequential
- You want to compare discrete categories (use bar chart)
- Data has many outliers (consider smoothing or other representations)

**Key reasoning:** Continuous line emphasizes flow and trend. Connecting points implies relationship between consecutive values.

---

### Scatter Plot

![Scatter Plot](images/scatter_dark.png)

**Use when:**
- Exploring relationship between two continuous variables
- Identifying correlations or patterns
- Detecting outliers or clusters

**Example scenarios:**
- Height vs. weight relationship
- Marketing spend vs. revenue
- Age vs. income distribution

**Avoid when:**
- One variable is categorical (use box plot or violin plot)
- Too many overlapping points (consider binning, alpha transparency, or hexbin plot)
- Showing time series (line chart is clearer)

**Key reasoning:** Position of each point shows two variables simultaneously. Patterns reveal correlations. No implied connection between points.

**Advanced variations:**
- Add color for 3rd dimension (categorical)
- Add size for 4th dimension (continuous) = bubble chart
- Add trendline to show correlation strength

---

### Histogram

**Use when:**
- Understanding distribution of continuous variable
- Identifying skewness, modality, or outliers
- Comparing distributions across groups (overlaid or side-by-side)

**Example scenarios:**
- Age distribution of customers
- Salary ranges in organization
- Response time distribution

**Avoid when:**
- Variable is categorical (use bar chart)
- You want to show exact values (use bar chart)
- Sample size is very small (<30 observations)

**Key reasoning:** Groups continuous data into bins to reveal shape of distribution. Bin size affects interpretation (test multiple bin counts).

**Best practices:**
- Try 30-50 bins for large datasets, 10-20 for small
- Ensure bins are equal width
- Consider adding density curve for continuous interpretation

---

### Box Plot

![Box Plot](images/box_dark.png)

**Use when:**
- Comparing distributions across categories
- Identifying outliers systematically
- Showing median, quartiles, and range simultaneously

**Example scenarios:**
- Salary distribution by department
- Test scores across classes
- Response times for different servers

**Avoid when:**
- Distribution is multimodal (box plot won't show this)
- You need to show exact distribution shape (use violin or density plot)
- Audience is unfamiliar with box plot interpretation

**Key reasoning:** Compact representation of distribution statistics. Easy to compare multiple groups. Formal definition of outliers (1.5×IQR).

**Interpretation guide:**
- Box: interquartile range (middle 50%)
- Line in box: median
- Whiskers: data within 1.5×IQR
- Points beyond whiskers: outliers

---

### Heatmap

![Heatmap](images/heatmap_dark.png)

**Use when:**
- Showing relationships across two categorical variables
- Visualizing correlation matrices
- Displaying intensity/frequency across grid

**Example scenarios:**
- Correlation between numerical features
- Activity patterns by hour and day of week
- Confusion matrix for classification results

**Avoid when:**
- More than one metric needs to be shown (use small multiples)
- Categories exceed 20×20 (becomes unreadable)
- Precise values are critical (add annotations or use table)

**Key reasoning:** Color encoding enables pattern recognition across many data points. Useful when both axes are categorical or discretized.

**Best practices:**
- Choose colormap appropriate for data type:
  - Sequential (one color): cumulative data
  - Diverging (two colors): data with meaningful center (e.g., 0)
  - Qualitative: categorical data
- Add value annotations for small matrices
- Order rows/columns meaningfully (by similarity or magnitude)

---

## Common Mistakes & Fixes

### Mistake 1: Using pie charts for many categories
**Problem:** Hard to compare slice sizes, especially when similar

**Fix:** Use horizontal bar chart sorted by value

**Reasoning:** Linear position is easier to judge than angles/areas

---

### Mistake 2: 3D charts
**Problem:** Perspective distorts values, making comparison difficult

**Fix:** Use 2D versions with good design

**Reasoning:** 3D adds no information, only confusion. Avoid unless absolutely necessary (rare)

---

### Mistake 3: Dual y-axes with different scales
**Problem:** Can exaggerate or hide relationships

**Fix:** Use separate plots or index both series to common baseline

**Reasoning:** Different scales can mislead. If necessary, clearly label both axes and explain in caption

---

### Mistake 4: Too many colors
**Problem:** Difficult to distinguish, cognitively overwhelming

**Fix:** Limit to 5-7 colors; use different line styles if more needed

**Reasoning:** Human perception can easily distinguish limited color palette. Beyond 7, identification becomes difficult

---

### Mistake 5: Cluttered plots
**Problem:** Too much information reduces readability

**Fix:** Simplify, use small multiples, or create interactive version

**Reasoning:** Each plot should convey ONE primary message. Additional details can be secondary or in separate plots

---

## Advanced Considerations

### For Time Series Analysis

**Questions to ask:**
- Is seasonality present? → Add seasonal decomposition
- Are there trend changes? → Highlight with annotations
- Multiple series? → Use line chart with clear legend or small multiples for >5 series
- Need to show uncertainty? → Add confidence intervals with shaded areas

---

### For Comparison Tasks

**Questions to ask:**
- How many categories? 
  - <7: Grouped bar chart
  - 7-15: Horizontal bar chart
  - >15: Consider filtering or grouping
- Are categories ordered? → Sort by value unless natural order exists
- Need to show parts of whole? → Stacked bar chart (but show percentages if totals differ)

---

### For Relationship Exploration

**Questions to ask:**
- Linear relationship expected? → Scatter with regression line
- Non-linear relationship? → Use scatter with lowess smoothing
- Categorical groupings present? → Color-code points by category
- Many variables? → Use pair plot or correlation heatmap first for overview

---

## Choosing Chart Libraries

### Matplotlib
**Best for:** Publication-quality static plots, fine-grained control, scientific plotting

**Use when:** You need precise customization, creating figures for papers, offline viewing

---

### Plotly
**Best for:** Interactive dashboards, web applications, exploratory analysis

**Use when:** Users need to zoom/pan/hover, creating dashboards, web deployment

---

### Seaborn
**Best for:** Statistical visualizations, quick exploratory analysis, attractive defaults

**Use when:** Doing statistical analysis, need common plots quickly, working in Jupyter notebooks

---

## Final Checklist

Before finalizing any visualization, verify:

- [ ] **Title:** Clearly states what the plot shows
- [ ] **Axes:** Both labeled with units
- [ ] **Legend:** Present if multiple series (positioned to not obstruct data)
- [ ] **Color:** Colorblind-friendly palette if showing to others
- [ ] **Scale:** Appropriate (usually 0 baseline for bar charts, adjusted for line charts)
- [ ] **Annotations:** Key insights highlighted
- [ ] **Simplicity:** Could anything be removed without losing meaning?
- [ ] **Context:** Is supporting text provided to guide interpretation?

**Core principle:** A good visualization communicates one clear message quickly. Everything else is secondary.

