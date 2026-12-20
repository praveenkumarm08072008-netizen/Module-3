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
    print("Palindrome")
else:
    print("Not Palindrome")
```

## Output
<img width="685" height="71" alt="Screenshot 2026-12-20 165614" src="https://github.com/user-attachments/assets/f8275aa3-e02f-4d17-beb5-06ffd7017df0" />

## Result
Thus,the given program executed Successfully.
