# 2D Steady-State Heat Equation Solvers

## Introduction

The steady-state two-dimensional heat (Laplace) equation is a classical partial differential equation that models the distribution of temperature in a thin, homogeneous plate with fixed boundary temperatures. Numerical solution of this equation is a fundamental problem in computational physics and engineering, with applications ranging from thermal management in electronics to geophysical heat flow.

This project provides a comprehensive Python toolkit and an interactive Streamlit application for solving the 2D steady-state heat equation on a rectangular domain. It implements a suite of state-of-the-art iterative algorithms-including Jacobi, Gauss-Seidel, Successive Over-Relaxation (SOR) with both 5-point and 9-point stencils, and the Conjugate Gradient method-allowing users to experiment with different approaches and compare their convergence behavior. For SOR methods, an automated optimizer searches for the optimal relaxation parameter, eliminating guesswork and reducing time to solution.

## Project Structure


```
2D-Steady-State-Heat-Equation-Solvers/
│
├── main.py
├── requirements.txt
│
├── application/
│   └── app.py
│
├── solvers/
│   ├── jacobi.py
│   ├── gauss_seidel.py
│   ├── gauss_seidel_with_5point_sor.py
│   ├── gauss_seidel_with_9point_sor.py
│   └── conjugate_gradient.py
│
└── utils/
    ├── create_coordinate_axes.py
    ├── grid_initialization.py
    ├── optimizer_for_gauss_seidel_with_sor.py
    └── convergence_visualization.py
```
