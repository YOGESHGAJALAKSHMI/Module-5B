# # NumPy Program: Find Indices Where Elements in Array x are Greater Than or Equal to Corresponding Elements in Array y

## 🎯 Aim
To write a Python program using **NumPy** that finds the indices where elements in array `x` are greater than or equal to their corresponding elements in array `y`.

## 🧠 Algorithm
1. **Import NumPy**: Import the NumPy library.
2. **Define Arrays**: Define two NumPy arrays, `x` and `y`, with the same shape (i.e., same number of elements).
3. **Use Boolean Indexing**: 
   - `x > y` gives a boolean array where elements of `x` are greater than `y`.
   - `x == y` gives a boolean array where elements of `x` are equal to `y`.
4. **Find Indices**: Use `np.where()` to get the indices where the conditions `x >= y` are satisfied.
5. **Print Indices**: Print the indices where the condition holds true.

## 🧾 Program
```
import numpy as np

x = np.array([10, 20, 30, 40, 50])
y = np.array([5, 20, 35, 30, 50])

print("x > y:", x > y)
print("x == y:", x == y)

indices = np.where(x >= y)

print("Indices:", indices)
```
## Output
<img width="347" height="91" alt="image" src="https://github.com/user-attachments/assets/b3368829-75b7-40df-b1b0-b5748942dd59" />

## Result
Thus, the Python program to find the indices where elements of array x are greater than or equal to elements of array y using NumPy Boolean indexing and np.where() was executed successfully.
