# Regex in Python: Filter Words Without the Letter 'e'

## 🎯 Aim

To write a Python program that filters out and returns all elements from a list *that do not contain the letter* *'e'* , using *regular expressions (regex)* .

## 🧠 Algorithm

1. Import the `re` module.
2. Define the list of words `l`.
3. Loop through each word `w` in `l` and keep only those where `re.search(r"e", w)` is `None` (no `'e'` found).
4. Store the filtered words in `r` and print `r`.

## 🧾 Program

```python
import re

l = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']
r = [w for w in l if not re.search(r"e", w)]
print(r)
```

## Output

```text
['goal', 'sit']
```

## Result

Thus, the Python program that filters out and returns all elements from a list that do not contain the letter 'e' using regular expressions has been written, executed, and verified successfully.
