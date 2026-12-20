# Functions in Python: Modulo Calculator

## 🎯 Aim
To write a Python program that defines a function which accepts two values and returns their **modulo** using the `%` operator.

## 🧠 Algorithm
1. Define a function called `result` that takes two arguments `a` and `b`.
2. Inside the function, compute the modulo using `a % b`.
3. Print the result of the modulo operation.
4. Get two integer inputs from the user.
5. Call the `result` function with the user-provided values.

## 🧾 Program
```
def modulo(a, b):
    return a % b

num1 = 10
num2 = 3

result = modulo(num1, num2)

print("Modulo of", num1, "and", num2, "is", result)
```

## Output
```
Modulo of 10 and 3 is 1
```
## Result
The Python program successfully calculates the modulo of two numbers using a user-defined function and the % operator.

10 % 3 = 1
