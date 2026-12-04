# Even-Factor Summation: Iterative vs. Recursive Complexity Analysis

A Python application that computes the sum of all even factors of a given integer `n` using iterative and recursive approaches, comparing their empirical execution times against theoretical time and space complexity.

## Problem Definition

Given a positive integer `n`, an **even factor** is any positive divisor `d` (`1 <= d <= n`) that satisfies both `n % d == 0` and `d % 2 == 0`.

**Example (`n = 12`):**
- All factors of `12`: `1, 2, 3, 4, 6, 12`
- Even factors: `2, 4, 6, 12`
- Total sum: `2 + 4 + 6 + 12 = 24`

## Algorithm & Complexity Comparison

Although both approaches share the same asymptotic time complexity, their memory footprints and practical execution speeds differ due to how Python manages loop iterations versus function call frames.

| Metric / Aspect | Iterative Approach | Recursive Approach |
| :--- | :--- | :--- |
| **Mechanism** | Single `for` loop iterating from `1` to `n` | Repeated self-referential function calls decrementing/incrementing state |
| **Time Complexity** | `O(n)` | `O(n)` |
| **Auxiliary Space** | `O(1)` (constant memory) | `O(n)` (linear call-stack growth) |
| **Practical Efficiency** | Faster; minimal instruction overhead | Slower; incurs stack-frame allocation and return overhead per call |
| **Scalability Limit** | Bounded only by execution time | Bounded by Python's recursion depth limit (`sys.getrecursionlimit()`) |

## Features

- Computes the sum of even factors for user-defined input values (`n`).
- Benchmarks execution time side by side between iterative and recursive implementations.
- Highlights the practical impact of call-stack overhead despite identical `O(n)` time complexity.

## Running Locally

1. Clone the repository:
   ```bash
   git clone [https://github.com/NadaThahira/even-factor-complexity-analysis.git](https://github.com/NadaThahira/even-factor-complexity-analysis.git)
   cd even-factor-complexity-analysis
   ```

2. (Optional) Create a virtual environment and install dependencies if `requirements.txt` is included:
   ```bash
   pip install -r requirements.txt
   ```

3. Run the program:
   ```bash
   # If using Streamlit UI:
   streamlit run app.py

   # Or if using CLI script:
   python main.py
   ```

4. Enter a positive integer `n` when prompted to view the even-factor sum and execution time comparison.
