# List Operations in Python: Sum of List Items

## 🎯 Aim
To write a Python program that calculates the **sum of all elements** in a list.

## 🧠 Algorithm
1. Define a list of numbers.
2. Use Python’s built-in `sum()` function to calculate the total.
3. Print the result.

## 🧾 Program

items=[100,200,300,400,500]

print(sum(items))

## Output
<img width="262" height="67" alt="Screenshot 2026-12-16 104304" src="https://github.com/user-attachments/assets/71b70524-4841-4682-a9af-39bf99562dab" />



## Result
Thus, the Python program that calculates the **sum of all elements** in a list is executed successfully and the output is verified.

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

# Module-3
# 🧹 Strings-Remove Nth Index Character from a String

## 🎯 Aim
To write a Python program that accepts a string and removes the character at a specified index.

## 🧠 Algorithm
1. Define a function named `remove` that takes the input string as an argument.
2. Read the index `n` from the user input.
3. Initialize an empty string `a` to store the new string.
4. Iterate over each index of the string using a `for` loop.
5. Check if the current index `i` is not equal to `n`.
6. If `i != n`, append the character at index `i` to string `a`.
7. After the loop, return the modified string `a`.
8. Print the final result.

## 💻 Program
n=int(input("Enter the index no:"))

def remove(a):

    for i in range(0,len(a)):
    
        if(i!=n):
            print(a[i],end='')
            
remove("Dragonsball")

## Output
<img width="377" height="130" alt="Screenshot 2026-12-16 104837" src="https://github.com/user-attachments/assets/ee9473ea-97a2-40ec-9161-ec8d2bb9fdd4" />


## Result
Thus, the  Python program that accepts a string and removes the character at a specified index is executed successfully and the output is verified.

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

n="google"

m=n

a=n[::-1]

if(m==a):
    print("The entered string is palindrome")
    
else:
    print("The entered string is not palindrome")

## Output
<img width="415" height="85" alt="Screenshot 2026-12-16 105108" src="https://github.com/user-attachments/assets/8497ea64-bed7-4fd3-8a3a-55377b212596" />


## Result
Thus, the Python program to check whether the string `"google"` is a **palindrome** or not, without using built-in palindrome checking functions is executed successfully and the output is verified.



## 🎯 Aim
To write a Python program that checks if the element `'n'` and the element `8` exist within a given tuple.

## 🧠 Algorithm
1. Define a tuple `x` with some letters and numbers.
2. Use the `in` operator to check if the string `'n'` exists within the tuple.
3. Use the `in` operator to check if the integer `8` exists within the tuple.
4. Print the results.

## 🧾 Program
x=("s", 8, "a", "v", "n", "w", "u", "r", "c", "g") 

print("n" in x) 

print(8 in x)


## Output
<img width="270" height="106" alt="Screenshot 2026-12-16 105259" src="https://github.com/user-attachments/assets/87fa4ed4-219c-4bf4-b43c-03e5182a68e6" />

## Result
Thus, the Python program that checks if the element `'n'` and the element `8` exist within a given tuple is verified and executed successfully.

