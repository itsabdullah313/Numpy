# NumPy Fundamentals and Array Operations

A hands-on Python project covering the fundamentals of **NumPy**, including array creation, manipulation, mathematical operations, indexing, filtering, and practical data analysis using business-related examples.

## Overview

This repository contains my practice and learning work with NumPy, one of the most widely used Python libraries for numerical computing and data manipulation.

The project focuses on understanding how NumPy arrays work, how they differ from traditional Python lists, and how they can be used to perform efficient numerical computations.

It also explores practical examples to understand how NumPy can be applied to real-world datasets.

## Topics Covered

### 1. NumPy Arrays and Basics
- Importing NumPy using `import numpy as np`.
- Creating 1D and 2D arrays from Python lists.
- Understanding the differences between Python lists and NumPy arrays.
- Comparing basic execution times.
- Creating arrays using:
  - `np.zeros()`
  - `np.ones()`
  - `np.full()`
  - `np.random.random()`
  - `np.arange()`

### 2. Vector, Matrix and Tensor
- Understanding vectors (1D arrays).
- Creating matrices (2D arrays).
- Working with tensors (multidimensional arrays).

### 3. Array Properties
Exploring important array attributes:
- `shape` – Returns the dimensions of an array.
- `size` – Returns the total number of elements.
- `ndim` – Returns the number of dimensions.
- `dtype` – Returns the data type of array elements.

### 4. Array Reshaping
- Reshaping arrays using `reshape()`.
- Transposing arrays using `.T`.
- Converting multidimensional arrays into 1D arrays using `flatten()`.

### 5. NumPy Array Operations
- Array slicing and indexing.
- Negative indexing.
- Accessing specific elements, rows, and columns.
- Sorting arrays using `np.sort()`.
- Sorting arrays row-wise and column-wise using the `axis` parameter.

### 6. Filtering and Masking
- Filtering elements using conditional expressions.
- Extracting even numbers.
- Creating Boolean masks.
- Filtering arrays using Boolean indexing.
- Using `np.where()` for conditional selection and replacement.
- Fancy indexing for selecting elements through specific indices.

### 7. Adding and Removing Data
- Combining arrays using `np.concatenate()`.
- Adding rows using `np.vstack()`.
- Adding columns using `np.hstack()`.
- Removing elements using `np.delete()`.
- Understanding array shape compatibility.

### 8. Advanced Operations with Business Examples
Applied NumPy operations to a sample restaurant sales dataset containing yearly sales information from 2021 to 2024.

The dataset includes:
- Paradise Biryani
- Beijing Bites
- Pizza Hub
- Burger Point
- Chai Point

Operations performed:
- Analyzing dataset dimensions.
- Calculating total sales across restaurants.
- Finding minimum and maximum sales.
- Calculating average sales per restaurant.
- Computing cumulative sales.
- Visualizing sales data using Matplotlib.

### 9. NumPy File Handling and Visualization
- Saving NumPy arrays using `np.save()`.
- Loading saved arrays using `np.load()`.
- Working with NumPy `.npy` files.
- Loading and visualizing image data.
- Displaying the NumPy logo and its inverted-color version using Matplotlib.

## Technologies and Libraries Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| NumPy | Numerical computing and array manipulation |
| Matplotlib | Data visualization |
| Time | Basic execution-time comparison |
| Jupyter Notebook | Interactive coding and experimentation |

## Installation and Setup

**1. Clone the repository**

```bash
git clone <your-repository-url>
```

**2. Navigate to the project directory**

```bash
cd <repository-name>
```

**3. Install the required libraries**

```bash
pip install numpy matplotlib
```

**4. Launch Jupyter Notebook**

```bash
pip install notebook
jupyter notebook
```

Open the notebook files and execute the cells to explore the concepts.

## Learning Outcomes

Through this work, I gained practical experience in:

- Understanding NumPy arrays and their advantages over Python lists.
- Performing efficient numerical operations.
- Manipulating multidimensional arrays.
- Applying indexing, slicing, sorting, and filtering techniques.
- Understanding array dimensions and compatibility.
- Performing basic statistical analysis on structured datasets.
- Visualizing numerical and image data.
- Saving and loading NumPy arrays.

## Future Scope

- Explore broadcasting and advanced mathematical operations.
- Work with larger real-world datasets.
- Perform advanced statistical analysis.
- Explore integration with Pandas and other data science libraries.
- Apply NumPy concepts to machine learning and data analytics projects.

---

**Note:** This repository represents my hands-on learning and experimentation with NumPy fundamentals and practical array operations.
