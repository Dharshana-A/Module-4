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
```python
list1 = [10, 20, 30, 40]

try:
    print(list1[5])
except IndexError:
    print("You're out of list range")
```

## Output
<img width="257" height="43" alt="596690724-fc9f1ab8-2916-48de-8a1c-3a650a0e8891" src="https://github.com/user-attachments/assets/a83df3f2-673a-441f-b4c4-11fa4e0ef3af" />

## Result
Thus, the Python program to handle an IndexError while accessing an element beyond the available range of a list was executed successfully and the output was verified.
