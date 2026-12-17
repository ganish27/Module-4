# Exception Handling in Python: Avoiding Index Errors

## 🎯 Aim
To write a Python program that handles an **IndexError** when trying to access an element beyond the available range of a list.

## 🧠 Algorithm
1. Define a list `list1` with some integer elements.
2. Use a **try-except** block:
   - In the `try` block, attempt to access an index that is out of range (e.g., `list1[5]`).
   - In the `except` block, catch the error and print a custom message `"You're out of list range"`.
3. Print the result based on whether the index access succeeds or fails.

## 🧾 Program
```
list1 = [10, 20, 30]

try:
    print(list1[5])
except IndexError:
    print("You're out of list range")
```
## Output
<img width="542" height="95" alt="739538383-f4809872-9f8a-41cd-9613-552f37efb6de" src="https://github.com/user-attachments/assets/c1a580b8-76f4-4452-8d64-4d7e7fa8bf93" />

## Result
The Python program to handle IndexError using try-except was executed successfully.
