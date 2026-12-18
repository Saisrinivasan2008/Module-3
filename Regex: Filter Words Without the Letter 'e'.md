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

<img width="760" height="373" alt="Screenshot 2026-12-18 124735" src="https://github.com/user-attachments/assets/63e3b8a4-d182-4e40-8bf2-1ea163f9481f" />



## Output

<img width="185" height="68" alt="Screenshot 2026-12-18 124523" src="https://github.com/user-attachments/assets/0de146a1-066b-490c-b549-9a6b5f7dfb7c" />


## Result
Thus the code was runned sucessfully.
