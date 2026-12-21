# 🔺 Looping(Patterns)-Pascal's Triangle Generator in Python

This project demonstrates a simple Python program to generate **Pascal’s Triangle**, where the number of rows is provided by the user.

---

## 🎯 Aim

To write a Python program that generates **Pascal's Triangle** using numbers. The number of rows is accepted from the user.

---

## 🧠 Algorithm

1. Start the program.
2. Input the number of rows from the user.
3. Loop from 0 to the number of rows.
4. For each row:
   - Print appropriate spaces to shape the triangle.
   - Compute values using the formula:  
     \[
     C(n, k) = \frac{n!}{k!(n-k)!}
     \]
5. Print all rows of Pascal’s Triangle.
6. End the program.

---

## 🧪 Program
```
from math import factorial

rows = int(input())

for n in range(rows):
    print(" " * (rows - n - 1), end="")
    for k in range(n + 1):
        print(factorial(n) // (factorial(k) * factorial(n - k)), end=" ")
    print()
```

## Sample Output
<img width="1492" height="325" alt="image" src="https://github.com/user-attachments/assets/db0a033f-50f8-4d78-8603-a0f9ce175b6f" />


## Result
Thus, the Python program to generate Pascal's Triangle for a given number of rows was written and executed successfully, and the output was verified.

