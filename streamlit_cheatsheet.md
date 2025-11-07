# Streamlit Cheat Sheet

## Basic App Structure

```python
import streamlit as st

st.title("My Data App")
st.header("Section Header")
st.subheader("Subsection")
st.text("Fixed width text")
st.markdown("**Bold** and *italic* text")
```

**Reasoning:** Use `st.title()` for main app title, `st.header()` for major sections, and `st.markdown()` for rich text formatting. This creates a clear visual hierarchy.

---

## Display Data

```python
import pandas as pd

df = pd.DataFrame({'A': [1, 2, 3], 'B': [4, 5, 6]})

st.dataframe(df)  # Interactive table
st.table(df)      # Static table
st.metric("Revenue", "$1.2M", "+12%")
```

**Reasoning:** Use `st.dataframe()` for large datasets requiring sorting/filtering. Use `st.table()` for small, static tables. Use `st.metric()` to highlight KPIs with delta indicators.

---

## User Input Widgets

```python
# Text input
name = st.text_input("Enter your name")

# Number input
age = st.number_input("Age", min_value=0, max_value=120)

# Select box
option = st.selectbox("Choose option", ["A", "B", "C"])

# Multi-select
choices = st.multiselect("Select multiple", ["X", "Y", "Z"])

# Slider
value = st.slider("Select value", 0, 100, 50)

# Checkbox
agree = st.checkbox("I agree")

# Radio buttons
choice = st.radio("Pick one", ["Option 1", "Option 2"])
```

**Reasoning:** Match widget to data type: `selectbox` for single choice from many options, `radio` for 2-4 visible options, `slider` for numeric ranges, `checkbox` for boolean toggles.

---

## File Upload

```python
uploaded_file = st.file_uploader("Choose a CSV file", type="csv")

if uploaded_file is not None:
    df = pd.read_csv(uploaded_file)
    st.write(df)
```

**Reasoning:** `file_uploader()` enables users to provide their own data. Specify `type` parameter to restrict file formats and prevent errors.

---

## Layouts

```python
# Columns
col1, col2, col3 = st.columns(3)
with col1:
    st.write("Column 1")
with col2:
    st.write("Column 2")

# Sidebar
with st.sidebar:
    st.header("Sidebar")
    filter_val = st.slider("Filter", 0, 100)

# Expander
with st.expander("See details"):
    st.write("Hidden content here")

# Tabs
tab1, tab2 = st.tabs(["Tab 1", "Tab 2"])
with tab1:
    st.write("Content for tab 1")
```

**Reasoning:** Use `columns()` for side-by-side content, `sidebar` for filters/controls, `expander` for optional details, and `tabs` for organizing related content without scrolling.

---

## Displaying Charts

```python
import matplotlib.pyplot as plt
import plotly.express as px

# Matplotlib
fig, ax = plt.subplots()
ax.plot([1, 2, 3], [4, 5, 6])
st.pyplot(fig)

# Plotly
fig = px.scatter(df, x="col1", y="col2")
st.plotly_chart(fig)

# Native charts
st.line_chart(df)
st.bar_chart(df)
```

**Reasoning:** Use `st.plotly_chart()` for interactive charts, `st.pyplot()` for static matplotlib figures, and native charts (`line_chart`, `bar_chart`) for quick, simple visualizations.

---

## Session State

```python
# Initialize
if 'counter' not in st.session_state:
    st.session_state.counter = 0

# Update
if st.button("Increment"):
    st.session_state.counter += 1

st.write(f"Counter: {st.session_state.counter}")
```

**Reasoning:** `session_state` preserves values across reruns. Essential for maintaining user interactions, multi-page state, and avoiding data reloading.

---

## Caching

```python
@st.cache_data
def load_data():
    df = pd.read_csv("large_file.csv")
    return df

@st.cache_resource
def init_model():
    model = load_ml_model()
    return model
```

**Reasoning:** Use `@st.cache_data` for data loading/transformations that return serializable objects. Use `@st.cache_resource` for non-serializable objects like ML models or database connections.

---

## Progress Indicators

```python
import time

# Progress bar
progress = st.progress(0)
for i in range(100):
    time.sleep(0.01)
    progress.progress(i + 1)

# Spinner
with st.spinner("Loading..."):
    time.sleep(2)
    st.success("Done!")
```

**Reasoning:** Always show progress for operations taking >1 second. Use `progress()` when you can track percentage, `spinner()` for indeterminate operations.

