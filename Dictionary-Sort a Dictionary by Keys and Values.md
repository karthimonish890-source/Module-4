# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

---

## 🎯 Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

---

## 🧠 Algorithm

1. **Start the program.**
2. **Define** a dictionary with key-value pairs.
3. **Sort by Keys**:
   - Use `sorted(dictionary.items())`
   - Convert the result to a dictionary using `dict()`
4. **Sort by Values**:
   - Use `sorted(dictionary.items(), key=lambda item: item[1])`
   - Convert the result to a dictionary using `dict()`
5. **Display** the original and sorted dictionaries.
6. **End the program.**

---

## 🧪Program
```
d = {'b': 'banana', 'a': 'apple', 'c': 'cherry'}

print("Keys in alphabetical order:")
print(sorted(d.keys()))

print("Values in alphabetical order:")
print(sorted(d.values()))

```
## Sample Output
<img width="321" height="75" alt="Screenshot 2026-12-18 222629" src="https://github.com/user-attachments/assets/2fefa4a5-b90e-4825-98e8-99fca88abaec" />


## Result
Thus, the Python program was executed successfully, and the expected output was obtained.

