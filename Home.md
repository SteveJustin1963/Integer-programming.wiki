Integer programming is a branch of optimization that deals with problems where some or all variables are constrained to take integer values. The techniques employed can range from mathematical theories to computational algorithms. Here's a breakdown of some commonly used techniques:

### Mathematical Formulation
- **Linearization**: Convert nonlinear constraints and objectives into linear forms, if possible.
- **Branch and Bound**: A widely used technique for solving mixed-integer programming problems. This method involves solving relaxed problems and using their solutions to bound the possible optimal solutions of the integer program.

### Cutting Planes
- **Gomory Cuts**: These are a type of cutting plane method specifically designed for integer programming.
- **Lift-and-Project Cuts**: These enhance the linear programming relaxation by adding extra constraints that cut off fractional vertices but do not remove any integer vertices.

### Decomposition Methods
- **Dantzig-Wolfe Decomposition**: This is particularly useful when you have a large number of variables that can be decomposed into smaller sub-problems.
- **Lagrangian Relaxation**: This involves relaxing some of the constraints to make a problem easier to solve, then iteratively adjusting penalties to reach a solution to the original problem.

### Heuristic Methods
- **Greedy Algorithms**: Quick, but possibly suboptimal, methods to find feasible solutions.
- **Local Search**: Techniques like simulated annealing, tabu search, or genetic algorithms to find approximate solutions.

### Dynamic Programming
- Used for problems with specific structure, such as stage-wise decisions or problems with a recursive relationship among decision variables.

### Special Algorithms
- Specialized algorithms like the Knapsack algorithm for problems that have unique structures.

### Software Tools
- Software like IBM's CPLEX, Gurobi, or the open-source solver GLPK can be used to solve integer programming problems without needing to implement algorithms manually.

### Sensitivity Analysis
- After solving the problem, sensitivity analysis can provide insights into how the optimal solution changes with modifications to the coefficients or constraints.

### Computational Complexity Considerations
- Integer programming problems are generally NP-hard, so understanding the computational complexity can give insights into whether an exact, approximate, or heuristic method should be used.

### Multi-objective Optimization
- Techniques for handling multiple conflicting objectives, like Pareto optimality or weighted sum methods.

Understanding the above techniques and when to apply them can greatly assist in effectively dealing with integer programming problems.