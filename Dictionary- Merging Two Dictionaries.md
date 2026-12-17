## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program
```
def merge():
    dict1 = {'a': 1, 'b': 2}
    dict2 = {'c': 3, 'd': 4}

    result = {**dict1, **dict2}
    print(result)

merge()
```
## Output
<img width="682" height="110" alt="739536916-8bed2671-7085-4152-9aec-2d6d583e1f5d" src="https://github.com/user-attachments/assets/79d52d50-201b-4dae-ba83-15a466973c7f" />

## Result
The Python program to merge two dictionaries using the ** unpacking operator was executed successfully.
