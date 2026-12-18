# File Handling in Python: Count Lines Not Starting with 'T'

## 🎯 Aim
To write a Python program that counts the number of lines in a text file `story.txt` that do **not** start with the alphabet `'T'`.

## 🧠 Algorithm
1. Open the file `story.txt` in **read mode**.
2. Initialize a counter `count` to zero.
3. Iterate through each line of the file:
   - Check if the first character of the line is **not** `'T'`.
   - If the line does not start with `'T'`, increment the `count` by 1.
4. After processing all lines, print the `count` value, which represents the number of lines that do not start with `'T'`.

## 🧾 Program
```
lines = [
    "This is Python",
    "Hello World",
    "Today is Monday",
    "Welcome to Python"
]

count = 0

for line in lines:
    if line[0] != 'T':
        count += 1

print("Number of lines:", count)

```

## Output
<img width="205" height="21" alt="image" src="https://github.com/user-attachments/assets/6bd47f8f-cb68-4e4e-982b-5a71931f5bbe" />

## Result
Thus, the Python program was executed successfully, and the expected output was obtained.
