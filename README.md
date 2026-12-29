# Purchase History Recommendation System

## Project Overview

This project is a Python-based Purchase History Analysis system that uses customer purchase records and product inventory data to identify recently purchased products for individual customers.

The system combines purchase history with inventory information using product IDs. It allows users to search using a customer code and retrieve their most recent unique product purchases.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Joblib
- Jupyter Notebook
- Requests

## Key Features

- Load customer purchase history.
- Load product inventory data.
- Process and clean purchase records.
- Merge purchase history with inventory information.
- Identify unique customers.
- Retrieve purchase records using customer codes.
- Sort purchases by date.
- Remove duplicate products.
- Retrieve up to 10 recently purchased unique products.
- Save processed data using Joblib.

## Dataset

The project uses two main datasets:

**1. Inventory Dataset (`inventorydata.pkl`)**

Contains product information, including:

- Product ID
- Product code
- Product name
- Product description
- Category name
- Subcategory name
- Brand name
- Image information

**2. Purchase History Dataset**

Contains customer purchase information, including:

- Product or variant ID
- Customer code
- Purchase year
- Purchase month
- Purchase day

The processed purchase data is saved as `product_list.pkl`.

## Project Workflow

1. Import the required Python libraries.
2. Load the product inventory dataset using Joblib.
3. Retrieve customer purchase history.
4. Select the required purchase information.
5. Convert product IDs into integer format.
6. Merge purchase records with inventory data.
7. Prepare the combined product purchase dataset.
8. Sort customer purchases by year, month, and day.
9. Remove duplicate product records.
10. Retrieve up to 10 recently purchased unique products for a given customer.
11. Save the processed dataset using Joblib.

## Main Function

### `customer(code)`

This function retrieves the most recent unique products purchased by a specific customer.

**How it works:**

- Accepts a customer code as input.
- Filters purchase records for that customer.
- Sorts purchases by year, month, and day in descending order.
- Removes duplicate product IDs.
- Returns up to 10 product IDs.

**Example:**

```python
customer("RGC1658833657")
```

**Example output:**

```python
[31927, 31966, 4492, 16752, 23867, 43452, 3142]
```

The output contains the product IDs of the customer's recent purchases.

## Processed Dataset

The processed purchase history is saved using Joblib.

```python
import joblib

joblib.dump(df, "product_list.pkl")
```

This allows the processed dataset to be loaded again without repeating the entire data preparation process.


## Installation

**Step 1: Clone the repository**

```bash
git clone https://github.com/aleenakv8/Purchase-History-Analysis.git
```

**Step 2: Navigate to the project directory**

```bash
cd Purchase-History-Analysis
```

**Step 3: Install the required libraries**

```bash
pip install pandas numpy matplotlib seaborn requests joblib jupyter
```

**Step 4: Run Jupyter Notebook**

```bash
jupyter notebook
```

Open `purchaseHistory.ipynb` and execute the notebook cells after providing the required dataset files and updating their paths.

## Learning Outcomes

- Data loading and preprocessing using Pandas.
- Combining purchase and inventory datasets.
- Customer-based data filtering.
- Sorting and removing duplicate records.
- Working with product IDs and customer codes.
- Saving and loading processed datasets using Joblib.
- Extracting recent purchase information.

## Project Details

- **Project Name:** Purchase History Analysis
- **Project Type:** Data Analysis Project
- **Domain:** Customer Purchase Analytics
- **Programming Language:** Python
- **Main Libraries:** Pandas, NumPy, Joblib
- **Core Functionality:** Customer-Based Purchase History Retrieval
