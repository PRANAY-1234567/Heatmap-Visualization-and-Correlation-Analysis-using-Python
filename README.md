# Heatmap Visualization and Correlation Analysis using Python

## Project Overview
This project demonstrates how to create heatmaps using Python libraries such as Pandas, Matplotlib, and Seaborn.

It covers correlation analysis between numerical columns in a DataFrame and the visualization of data using different heatmap customization options.

## Technologies Used
- **Python** – Programming language
- **Pandas** – DataFrame creation and correlation analysis
- **Matplotlib** – Data visualization
- **Seaborn** – Heatmap visualization

## Dataset
The project uses sample student data containing three columns:

| SNAME | HOUR | MARKS |
|---|---:|---:|
| Abhi | 1 | 10 |
| Banu | 2 | 20 |
| Ravi | 3 | 30 |
| Rohan | 4 | 40 |
| Ravan | 5 | 50 |
| Lovely | 6 | 60 |
| Rahul | 7 | 70 |

## Project Tasks

### 1. DataFrame Creation
- Created a dataset using student names, study hours, and marks.
- Converted the dictionary into a Pandas DataFrame.
- Selected numerical columns (HOUR and MARKS).

### 2. Correlation Analysis
- Used the `corr()` function to calculate the correlation between HOUR and MARKS.
- Generated a correlation matrix to understand the relationship between numerical variables.

### 3. Basic Heatmap
- Created a heatmap using the selected numerical data.
- Visualized the correlation matrix using Seaborn.

### 4. Customized Heatmap
Created another heatmap using a sample 2D dataset with the following customization options:

| Parameter | Description |
|---|---|
| `annot=True` | Displays values inside heatmap cells |
| `vmin=0` | Sets minimum color scale value |
| `vmax=10` | Sets maximum color scale value |
| `linewidths=0.5` | Adds space between cells |
| `linecolor="red"` | Sets cell border color |
| `fmt="d"` | Displays annotations as integers |
| `cmap="rocket"` | Applies the Rocket color palette |
| `cbar=True` | Displays the color bar |
| `annot_kws` | Customizes annotation text |
| `cbar_kws` | Customizes the color bar label |
| `xticklabels` | Sets X-axis labels |
| `yticklabels` | Sets Y-axis labels |

## Python Libraries Installation

Install the required libraries using pip:

```bash
pip install pandas matplotlib seaborn
```

## How to Run the Project

1. Install Python on your system.
2. Install the required libraries.
3. Copy the project code into a Python file or Jupyter Notebook.
4. Run the code.
5. View the generated heatmaps.

## Key Learnings
- Creating DataFrames using Pandas.
- Selecting specific DataFrame columns.
- Calculating correlation between numerical variables.
- Creating heatmaps using Seaborn.
- Customizing heatmaps with different parameters.
- Understanding color scales, annotations, and labels.

## Conclusion
This project helped me understand correlation analysis and data visualization using Seaborn. I learned how to create basic and customized heatmaps to represent numerical data in a visual format.

