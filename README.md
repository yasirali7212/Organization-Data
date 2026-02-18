# Organizations Dataset

This dataset contains information about 100,000 organizations, including their location, industry, and size.

## File Structure

The main file is `organizations-100000.xlsx`, which contains two sheets:

1.  **organizations-100000**: The primary dataset with raw data.
2.  **Sheet1**: A summary pivot table showing the total number of employees by industry.

There is also a CSV version of the raw data available as `organizations-100000.csv`.

## Data Dictionary (Sheet: `organizations-100000`)

The dataset includes the following columns:

| Column Name | Description | Data Type |
| :--- | :--- | :--- |
| **Index** | Unique identifier for the record | Integer |
| **Organization Id** | Unique ID for the organization | String |
| **Name** | Name of the organization | String |
| **Website** | Website URL of the organization | String |
| **Country** | Country where the organization is based | String |
| **Description** | Brief description of the organization | String |
| **Founded** | Year the organization was founded | Integer |
| **Industry** | Industry sector of the organization | String |
| **Number of employees** | Total count of employees | Integer |

## Usage

You can load this dataset using Python and pandas:

```python
import pandas as pd

# Load the raw data sheet
df = pd.read_excel('organizations-100000.xlsx', sheet_name='organizations-100000')

# Display the first few rows
print(df.head())

# Load the summary sheet
summary_df = pd.read_excel('organizations-100000.xlsx', sheet_name='Sheet1')
print(summary_df.head())
```
