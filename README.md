## Algebra preconditionings for 2D Riesz distributed-order space-fractional diffusion equations on convex domains

This repository contains the Python implementation for benchmarking Strang circulant and Tau preconditioners applied to Krylov subspace solvers (CG and GMRES) for solving 2D time-dependent Riesz distributed-order space-fractional diffusion equations on convex domains. 

This implementation replicates and validates the numerical experiments presented in:
> **Algebra preconditionings for 2D Riesz distributed-order space-fractional diffusion equations on convex domains**  
> Mariarosa Mazza, Stefano Serra-Capizzano, Rosita Luisa Sormani  
> *Numerical Linear Algebra with Applications*, 31(3), e2536 (2024).  
> DOI: [10.1002/nla.2536](https://doi.org/10.1002/nla.2536)

The repository includes three numerical test cases corresponding to Section 5 of the reference paper.

## Installation & Requirements

Requires Python 3.8+ and standard scientific packages as specified in `requirements.txt`.

## Usage

Execute the main script directly from the terminal:

```bash
python src/main.py
```

### Example selection
To select which example to run, open `main.py` and uncomment the example instance you wish to execute in the `if __name__ == "__main__":` block, while keeping the others commented out:

```python
# SELECT EXAMPLE
ex = Example1(nx, ny, time_steps, final_time, quadrature_points)
# ex = Example2(nx, ny, time_steps, final_time, quadrature_points, eta=eta)
# ex = Example3(nx, ny, time_steps, final_time, quadrature_points, eta=eta)
```

### Sample output
The benchmark script prints tabular outputs for iteration counts, CPU execution times and relative 2-norm errors, followed by a 3D visualization:

```text
=== Iteration counts: ===
          Strang  Tau
(n1, n2)             
(16, 16)     8.0  5.0
(32, 32)     9.7  5.0
(64, 64)    12.1  5.0

=== CPU execution times (s) ===
            Strang       Tau
(n1, n2)                    
(16, 16)  0.002555  0.001737
(32, 32)  0.003525  0.002173
(64, 64)  0.015407  0.006756

=== Relative 2-norm errors ===
             Error
(n1, n2)          
(16, 16)  0.010501
(32, 32)  0.000949
(64, 64)  0.002404
```

## Repository structure

```text
.
├── docs
|    └── DistributedFDE.pdf     # The reference paper
├── src
|    ├── main.py                # Entry point
|    ├── simulation_setup.py    # Iterative solver wrapper and 3D plotting
|    └── examples_setup.py      # Core math operators and example definitions
└── README.md                   # Project documentation


```

### Module breakdown

**`main.py`**:
* Sets benchmark parameters.
* Calls `benchmark_preconditioners()` to evaluate convergence rates (average number of iterations per time step), execution time (CPU seconds) and relative 2-norm errors.
* Outputs pandas DataFrames and displays 3D surface comparisons.

**`simulation_setup.py`**:
* `IterationCounter`: Tracks iteration counts for SciPy iterative solvers.
* `run_solver()`: Manages time-stepping, executes solvers (`cg`, `gmres`) and returns average iterations and CPU times over multiple repetitions (`reps`).
* `plot_solution()`: Generates 3D Matplotlib surface plots of the approximate solution and, when available, the exact solution.

**`examples_setup.py`**:
* `Penalization`: Dataclass handling domain geometry masks and penalization parameters.
* `Operators`: SciPy `LinearOperator` wrappers for fast Toeplitz matrix-vector products (via circulant embedding and FFT) and preconditioner applications (via 2D FFT for Strang circulant preconditioner and via 2D DST-I for Tau preconditioners).
* `BaseExample`: Abstract base class setting up temporal grids, quadrature grids ($\alpha$), and weights ($\omega$).
* `Example1`, `Example2`, `Example3`: Concrete implementations of numerical tests.

## License and citation
This project is open-source and released under the MIT License.

For questions, bug reports, or research collaboration: rositaluisa.sormani@uninsubria.it

If you use this code in your research or project, please cite the original publication:

```bibtex
@article{MazzaSerraCapizzanoSormani2024,
  author  = {Mazza, Mariarosa and Serra-Capizzano, Stefano and Sormani, Rosita Luisa},
  title   = {Algebra preconditionings for 2D Riesz distributed-order space-fractional diffusion equations on convex domains},
  journal = {Numerical Linear Algebra with Applications},
  volume  = {31},
  number  = {3},
  pages   = {e2536},
  doi     = {10.1002/nla.2536},
  year    = {2024}
}

```