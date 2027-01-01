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
Input file: [`story.txt`](./story.txt)

```python
with open("story.txt", "r", encoding="utf-8") as file:
    count = 0
    for line in file:
        if not line.startswith('T'):
            count += 1

print("Number of lines not starting with 'T':", count)
```
## Output
<img width="560" height="160" alt="image" src="https://github.com/user-attachments/assets/e270a3b3-2f96-454b-a671-158144221747" />


## Result
Thus, the Python program to count the number of lines in `story.txt` that do not start with `'T'` was executed successfully and the output was verified.

