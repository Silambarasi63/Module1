# EX 1:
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
```python
a = int(input("Enter a number: "))

if a % 2 == 0:
    print("EVEN")
else:
    print("ODD")

DEVELOPED BY: JINITH KUMAR V
REGISTER NO: 212225040157
```
## Output
<img width="1242" height="257" alt="image" src="https://github.com/user-attachments/assets/5cd83d42-6c27-45f6-a497-60d18c3b3530" />

## Result
Thus, the Python program to check whether a number is even or odd using if...else statement was executed successfully.

# EX 2:
# Datatypes-Boolean Expression Evaluation in Python

## 🎯 Aim
To write a Python program that evaluates and prints the results of boolean and arithmetic expressions involving `True` and `False`.

## 🧠 Algorithm
1. Set variable `a` to the result of the expression `0 == True`.
2. Set variable `b` to the result of the expression `False == False`.
3. Set variable `c` to the result of the expression `True + True`.
4. Set variable `d` to the result of the expression `False + 9`.
5. Print the value of `a` with the label "a is".
6. Print the value of `b` with the label "b is".
7. Print the value of `c` with the label "c:".
8. Print the value of `d` with the label "d:".

## 🧾 Program
```python
a = (0 == True)
b = (False == False)
c = (True + True)
d = (False + 9)

print("a is", a)
print("b is", b)
print("c:", c)
print("d:", d)
```
## Output
<img width="1261" height="366" alt="Screenshot 2026-05-24 194459" src="https://github.com/user-attachments/assets/f3c68e81-ff2d-4d17-8875-39782da8d1ad" />


## Result
Thus the given program executed Successfully

# EX 3:
# Datatypes-Character Literal in Python

## 🎯 Aim
To write a Python program that prints the characters `'T'` and `'a'` using character literals.

## 🧠 Algorithm
1. Print the character `'T'`.
2. Print the character `'a'`.

## 🧾 Program
```python

print('T')
print('a')
```

## Output
<img width="1390" height="217" alt="Screenshot 2026-05-24 194813" src="https://github.com/user-attachments/assets/05d948cb-465b-4650-b8f4-95d13dd85f53" />


## Result
Thus the given program executed Successfully.

# EX 4:
# 🧮 Datatypes-Complex Number Creation in Python

## 🎯 Aim
To write a Python program that reads two integers, creates a complex number using them, and then prints the complex number along with its real and imaginary parts.

## 🧠 Algorithm
1. Read an integer input from the user and assign it to the variable `a` (real part).
2. Read another integer input from the user and assign it to the variable `b` (imaginary part).
3. Create a complex number `x` using the `complex(a, b)` function.
4. Print the complex number `x`.
5. Print the real part of `x` using `x.real`.
6. Print the imaginary part of `x` using `x.imag`.

## 💻 Program
```python
a = int(input("Enter real part: "))
b = int(input("Enter imaginary part: "))

x = complex(a, b)

print("Complex number:", x)
print("Real part:", x.real)
print("Imaginary part:", x.imag)
```

## Output
<img width="1219" height="369" alt="Screenshot 2026-05-24 195207" src="https://github.com/user-attachments/assets/97f620da-ddc1-4ba5-9749-e6881c224fc3" />


## Result
Thus the given program executed Successfully.

# EX 5:
# Datatypes-Read and Print a String in Python

## 🎯 Aim
To write a Python program to read a string from the user and then print it.

## 🧠 Algorithm
1. Assign a variable named `men_stepped_on_the_moon`.
2. Use `input()` to read a string from the user and store it in the variable.
3. Print the value stored in the variable.

## 🧾 Program
```python
men_stepped_on_the_moon=input("Enter a string: ")
print(men_stepped_on_the_moon)
```

## Output
<img width="1271" height="242" alt="Screenshot 2026-05-24 200640" src="https://github.com/user-attachments/assets/081372a8-92f4-4f41-90b8-a5178f3a8a5f" />

## Result
Thus the given program executed successfully.
