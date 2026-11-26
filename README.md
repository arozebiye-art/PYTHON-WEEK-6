# PLP Python Week 6 - Safe Functions

## Files

- `safe_tools.py` - Contains three safe functions: safe_divide, safe_number, and get_field.
- `README.md` - Explains the project and how error handling works.

## Question: Why can the if check not catch abc on its own?

An if statement can check conditions, but it does not automatically catch errors that happen when converting text into numbers. Using try/except with ValueError allows the program to handle invalid input such as "abc" without crashing.