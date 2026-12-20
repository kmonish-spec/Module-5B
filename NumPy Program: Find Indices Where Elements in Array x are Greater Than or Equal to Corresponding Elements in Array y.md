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

<img width="683" height="642" alt="image" src="https://github.com/user-attachments/assets/02e02ce3-6e6b-46a6-8e6b-f65b61a00a6d" />


## Output
<img width="692" height="352" alt="image" src="https://github.com/user-attachments/assets/d19d99d6-f420-4645-bc53-70b79c8af9fa" />

## Result
Thus, the Python program using NumPy to find the indices where elements in array x are greater than or equal to their corresponding elements in array y using np.where() was written and executed successfully.
