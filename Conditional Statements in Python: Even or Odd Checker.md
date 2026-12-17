# Conditional Statements in Python: Even or Odd Checker

## 🎯 Aim
To write a Python program to check whether the given number is **even** or **odd** using `if...else` statements.

## 🧠 Algorithm
1. Get an input from the user.
2. Convert the input to an integer and store it in a variable `a`.
3. Use the modulo operator `%` to check if `a % 2 == 0`.
   - If true, print `"EVEN"`.
   - Else, print `"ODD"`.
4. End the program.

## 🧾 Program
# Get input from the user and convert it to an integer
a = int(input("Enter a number: "))

# Check whether the number is even or odd
if a % 2 == 0:
    print("EVEN")
else:
    print("ODD")

## Output
Enter a number: 8
EVEN
Enter a number: 7
ODD

## Result
Thus, the Python program to check whether a given number is even or odd using if...else statements was written, executed, and verified successfully.
Watch this step-by-step walkthrough to see how user input and the modulo operator work together in Python:
