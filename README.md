# 📈 Python Compound Interest Calculator

A command-line script that calculates the total amount (principal + interest) earned using the compound interest formula.

The script includes robust input validation to ensure that the principal, rate, and time are all non-negative numbers before performing the calculation.

---

## ✨ Features

-   **Compound Interest Calculation:** Uses the standard formula `Total = P * (1 + R/100)^T`.
-   **User Input:** Interactively prompts the user for principal, annual interest rate, and time in years.
-   **Input Validation:** Includes `while` loops to repeatedly ask for input if the user enters a negative value for principal, rate, or time.
-   **Formatted Output:** Displays the final calculated amount as a currency, rounded to two decimal places (e.g., `$1628.89`).

---

## 🛠️ Technologies Used

-   **Python 3.x**

---

## 💻 How to Run

1.  Save the code as a Python file (e.g., `compound_interest.py`).
2.  Run the file from your terminal:

    ```bash
    python compound_interest.py
    ```

---

## 🧩 Example Usage

### Example 1: Successful Calculation

```bash
Enter the principle amount: 1000
Enter the rate of interest: 5
Enter the time in years: 10
The total amount after 10.0 years is: $1628.89