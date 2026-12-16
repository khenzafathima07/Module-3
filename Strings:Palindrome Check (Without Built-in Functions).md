# Strings-Palindrome Check in Python (Without Built-in Functions)

## 🎯 Aim
To write a Python program to check whether the string `"google"` is a **palindrome** or not, without using built-in palindrome checking functions.

## 🧠 Algorithm
1. Assign the string `"google"` to a variable.
2. Reverse the string manually using slicing (`[::-1]`).
3. Compare the original string with the reversed string.
   - If they are equal, print that the string is a palindrome.
   - Otherwise, print that it is not a palindrome.
4. Execute the program.

## 🧾 Program
```
s = "google"
rev = s[::-1]
if s == rev:
    print(s, "is a palindrome")
else:
    print(s, "is not a palindrome")
```

## Output
<img width="577" height="400" alt="Screenshot 2026-12-16 153709" src="https://github.com/user-attachments/assets/ec6acc7c-c8c7-4cee-890e-6fcc4f5bc9ea" />

## Result
Thus the Python program to check if a string is a palindrome without built-in functions was executed successfully and the output is verified.
