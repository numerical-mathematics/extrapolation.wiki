All tests implemented are in regression_tests.py file.

TESTS: regression tests (dense and not dense) and convergence tests (dense and not dense) for 'midpoint explicit','midpoint implicit','midpoint semi implicit','euler explicit' and 'euler semi implicit' methods.

MORE TESTS: interpolation polynomials convergence test and interpolation derivatives convergence test for symmetric and non-symmetric interpolation.

IMPORTANT 1: regression tests values (decimal values) can vary depending on the machine that executes the tests. Therefore they are deactivated (user can activate them in their computer and modify the expected regression values before modifying the code).

IMPORTANT 2: convergence tests are very slow (and exhaustive), if developer is only changing code performance that should not affect the results (refactoring code, removing unused variables...), deactivate all convergence tests and run only the regression tests (non_dense_tests() and dense_tests()) to have a faster check on whether the changes have broken the code. Why? Because if regression tests do not break then the rest of the tests won't either.

MORE IMPORTANT: Other developing changes can change slightly the regression tests, but should not break the convergence tests (doAllConvergenceTests(), checkInterpolationPolynomial() and checkDerivativesForPolynomial()). UNLESS it is a bug (should be an open issue, some very few convergence tests do not behave exactly as expected)