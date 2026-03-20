# Machine Learning Algorithms

This repository contains implementations of various machine learning algorithms in Python.


## Contents

- `LinearRegression.py`: Implementation of the Linear Regression algorithm
- `LogisticRegression.py`: Implementation of the Logistic Regression algorithm

## Installation

Clone the repository:

```bash
git clone https://github.com/ahsannadir/ml-algorithms.git
cd ml-algorithms
```

## Requirements

- Python 3.x
- NumPy

Install dependencies:

```bash
pip install numpy
```

## Usage

Each algorithm is implemented as a Python class. Import and use them in your code.

Example for Linear Regression:

```python
from LinearRegression import LinearRegression

# Create an instance
lr = LinearRegression()

# Fit the model
lr.fit(X_train, y_train)

# Make predictions
predictions = lr.predict(X_test)
```

Example for Logistic Regression:

```python
from LogisticRegression import LogisticRegression

# Create an instance
lr = LogisticRegression()

# Fit the model
lr.fit(X_train, y_train)

# Make predictions
predictions = lr.predict(X_test)
```

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.