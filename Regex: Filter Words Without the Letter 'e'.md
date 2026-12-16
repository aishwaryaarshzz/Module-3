# Regex in Python: Filter Words Without the Letter 'e'

## 🎯 Aim
To write a Python program that filters out and returns all elements from a list **that do not contain the letter `'e'`**, using **regular expressions (regex)**.

## 🧠 Algorithm
1. Import the `re` module.
2. Initialize an empty list `l1` to store results.
3. Define a list of words:  
   `items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']`
4. Iterate through each word in the list:
   - Use `re.search(r"e", i)` to check if the word contains `'e'`.
   - If **not**, append the word to `l1`.
5. Print the final filtered list.

## 🧾 Program
<img width="531" height="191" alt="Screenshot 2026-12-16 104201" src="https://github.com/user-attachments/assets/795f4542-6f1a-4caf-b172-447eacf80c60" />

## Output
<img width="172" height="50" alt="Screenshot 2026-12-16 104231" src="https://github.com/user-attachments/assets/0176d1c8-6080-4fd5-b94e-ace01a07e6d5" />

## Result
Successfully wrote a Python program that filters out and returns all elements from a list that do not contain the letter 'e', using regular expressions (regex).
