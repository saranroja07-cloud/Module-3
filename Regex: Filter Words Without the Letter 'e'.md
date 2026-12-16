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

import re

l1 = []

items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']

for i in items:

    if not re.search(r"e", i):
    
        l1.append(i)
        
print("Words without 'e':", l1)


## Output
<img width="350" height="102" alt="Screenshot 2026-12-16 104628" src="https://github.com/user-attachments/assets/b8b9d6e5-20b1-463c-b08c-2f2f3ce4a4c2" />


## Result

Thus, the Python program that filters out and returns all elements from a list **that do not contain the letter `'e'`**, using **regular expressions (regex) is executed successfully and the output is verified.
