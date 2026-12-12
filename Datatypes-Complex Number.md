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
~~~
# Read two integers from the user
real_part = int(input("Enter the real part (integer): "))
imag_part = int(input("Enter the imaginary part (integer): "))

# Create a complex number
complex_num = complex(real_part, imag_part)

# Print the complex number and its parts
print("Complex number:", complex_num)
print("Real part:", complex_num.real)
print("Imaginary part:", complex_num.imag)

~~~

## Output
~~~
Enter the real part (integer): 4
Enter the imaginary part (integer): -5
Complex number: (4-5j)
Real part: 4.0
Imaginary part: -5.0
~~~

## Result
Thus, the Python program to read two integers, create a complex number, and display its real and imaginary parts has been executed and verified successfully.
