Multivariable Linear Regression From Scratch

A simple implementation of Multivariable Linear Regression using Python, NumPy, Pandas, and Matplotlib.

This project was built from scratch for learning purposes without using Scikit-learn.

Features

- Multivariable Linear Regression
- Cost function
- Gradient Descent
- Feature scaling
- Model parameter optimization
- Cost visualization

Dataset

The model uses a house price dataset with multiple features:

- Square Footage
- Number of Bedrooms
- Number of Bathrooms
- Year Built
- Lot Size
- Garage Size
- Neighborhood Quality

The target variable is:

- House Price

Algorithm

The model learns the parameters using Gradient Descent.

The cost function used is:

J(θ) = 1/(2m) Σ(hθ(x) - y)²

At each iteration, Gradient Descent updates the model parameters in order to minimize the cost.

Implementation

The model was implemented manually using NumPy instead of using a machine learning library such as Scikit-learn.

The implementation includes:

1. Loading the dataset
2. Feature scaling
3. Adding the bias term
4. Initializing the parameters
5. Calculating the prediction error
6. Updating the parameters using Gradient Descent
7. Calculating the cost at each iteration

Results

The cost decreases as the number of iterations increases, showing that the Gradient Descent algorithm is learning the model parameters.

Cost vs Iterations

"Cost vs Iterations" (plot_cost.png)

Technologies

- Python
- NumPy
- Pandas
- Matplotlib

Note:

Scikit-learn was not used.
