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
```python
d = {'b': 'banana', 'a': 'apple', 'c': 'cherry'}
print("Original Dictionary:", d)
# Sort by keys
sort_key = dict(sorted(d.items()))
print("Sorted by Keys:", sort_key)
# Sort by values
sort_value = dict(sorted(d.items(), key=lambda item: item[1]))
print("Sorted by Values:", sort_value)

```
## Sample Output
```text
Original Dictionary: {'b': 'banana', 'a': 'apple', 'c': 'cherry'}
Sorted by Keys: {'a': 'apple', 'b': 'banana', 'c': 'cherry'}
Sorted by Values: {'a': 'apple', 'b': 'banana', 'c': 'cherry'}
```
## Result
Thus, the Python program successfully sorts a dictionary alphabetically by keys and values
