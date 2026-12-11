# Regex in Python: Filter Words Without the Letter 'e'

## 🎯 Aim

To write a Python program that filters out and returns all elements from a list *that do not contain the letter* *'e'* , using *regular expressions (regex)* .

## 🧠 Algorithm

1. Import the `re` module.
2. Create a list of words `l`.
3. Create an empty list `r` to store words without `'e'`.
4. Use a `for` loop to check each word `w` in `l` one by one:
   - Check if `'e'` is not found in `w` using `not re.search(r"e", w)`.
   - If true, add `w` to `r`.
5. Print `r`.

## 🧾 Program

```python
import re

l = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']
r = []

for w in l:
    if not re.search(r"e", w):
        r.append(w)

print(r)
```

## Output

```text
['goal', 'sit']
```

## Result

Thus, the Python program that filters out and returns all elements from a list that do not contain the letter 'e' using regular expressions has been written, executed, and verified successfully.
