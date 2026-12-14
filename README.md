# ATM Simulation (Python)

A simple ATM program that runs in the terminal. The user enters a card name and a PIN. After login, the user can withdraw money, check the balance, add money, or exit.

This is a beginner project to practice `if` statements, `while` loops, functions and dictionaries.

## Features

- Card check: the program asks for a card name and stops if the card is not in the list.
- PIN check: the program asks for a PIN and shows "Wrong PIN" if it does not match.
- Withdraw money: the program checks the balance first. If the balance is too low, it shows "Insufficient bank balance".
- Check balance: shows the current balance.
- Add money: adds the amount to the balance and shows the new balance.
- Exit: closes the session with a thank you message.
- Invalid menu choice: the program shows a message and asks again.

## Test Accounts

| Card  | PIN | Balance |
|-------|-----|---------|
| SBI   | 123 | 100     |
| ICICI | 456 | 10      |
| HDFC  | 789 | 200     |

## How to Run

1. Install Python 3. No other package is needed.
2. Save the file as `Atm_Simulation.py`.
3. Open a terminal in the folder of the file.
4. Run this command:

```bash
python Atm_Simulation.py
