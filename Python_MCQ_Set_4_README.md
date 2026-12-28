# 🐍 Python MCQ Practice – Set 4

![Python](https://img.shields.io/badge/Language-Python-blue?logo=python&logoColor=white)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy%20to%20Hard-orange)
![Questions](https://img.shields.io/badge/Questions-15-success)

Welcome to **Python MCQ Practice – Set 4**! This set contains 5 Easy, 7 Moderate, and 3 Hard questions to strengthen your Python fundamentals and output-prediction skills.

## 📊 Test Overview

| Level | Questions |
|---|---:|
| 🟢 Easy | 5 |
| 🔵 Moderate | 7 |
| 🔴 Hard | 3 |
| **Total** | **15** |

**Total Marks:** 15 · **Marks per question:** 1

---

## 🟢 Easy Level

### Q1. What will be the output?
```python
x = 15
print(x % 4)
```
- A. `2`
- B. `3`
- C. `4`
- D. `1`

### Q2. Which function is used to find the maximum value in a list?
- A. `min()`
- B. `max()`
- C. `sum()`
- D. `len()`

### Q3. What will be the output?
```python
name = 'Python'
print(name.upper())
```
- A. `python`
- B. `PYTHON`
- C. `Python`
- D. Error

### Q4. Which of the following is a Boolean value in Python?
- A. `'True'`
- B. `1`
- C. `True`
- D. `'False'`

### Q5. What will be the output?
```python
x = [5, 10, 15]
print(x[0])
```
- A. `5`
- B. `10`
- C. `15`
- D. Error

---

## 🔵 Moderate Level

### Q6. What will be the output?
```python
x = [1, 2, 3]
x.extend([4, 5])
print(x)
```
- A. `[1, 2, 3, [4, 5]]`
- B. `[1, 2, 3, 4, 5]`
- C. `[4, 5]`
- D. Error

### Q7. What will be the output?
```python
x = 'Data Science'
print(x.count('a'))
```
- A. `1`
- B. `2`
- C. `3`
- D. `4`

### Q8. What will be the output?
```python
a = [10, 20, 30, 40]
print(a[-2])
```
- A. `10`
- B. `20`
- C. `30`
- D. `40`

### Q9. What will be the output?
```python
x = 10
if x > 5 and x < 15:
    print('Valid')
else:
    print('Invalid')
```
- A. `Valid`
- B. `Invalid`
- C. `True`
- D. Error

### Q10. Which method is used to add an element to a set?
- A. `append()`
- B. `insert()`
- C. `add()`
- D. `extend()`

### Q11. What will be the output?
```python
def square(n):
    return n * n

print(square(4))
```
- A. `8`
- B. `12`
- C. `16`
- D. `20`

### Q12. What will be the output?
```python
x = {'a': 10, 'b': 20}
print(x.get('c', 30))
```
- A. `None`
- B. `0`
- C. `30`
- D. Error

---

## 🔴 Hard Level

### Q13. What will be the output?
```python
x = [1, 2, 3, 4]
print(x[::-2])
```
- A. `[4, 2]`
- B. `[1, 3]`
- C. `[4, 3, 2, 1]`
- D. `[3, 1]`

### Q14. What will be the output?
```python
def calculate(a, b):
    a = a + 5
    b.append(10)

x = 5
y = [1, 2]
calculate(x, y)
print(x, y)
```
- A. `10 [1, 2]`
- B. `5 [1, 2, 10]`
- C. `10 [1, 2, 10]`
- D. `5 [1, 2]`

### Q15. What will be the output?
```python
numbers = [1, 2, 3, 4, 5]
result = [x * 2 for x in numbers if x % 2 == 0]
print(result)
```
- A. `[2, 4, 6, 8, 10]`
- B. `[4, 8]`
- C. `[2, 6, 10]`
- D. `[4, 6, 8]`

---

## ✅ Answer Key & Explanations

| Question | Correct Answer | Explanation |
|---|---|---|
| 1 | **B** | `15 % 4` returns 3 because `%` gives the remainder. |
| 2 | **B** | `max()` returns the largest value in an iterable. |
| 3 | **B** | `upper()` converts alphabetic characters to uppercase. |
| 4 | **C** | `True` without quotation marks is a Boolean value. |
| 5 | **A** | List indexing starts at zero, so `x[0]` returns 5. |
| 6 | **B** | `extend()` adds each supplied element individually to the list. |
| 7 | **B** | The character `'a'` appears twice in `'Data Science'`. |
| 8 | **C** | Index `-2` refers to the second-last element, 30. |
| 9 | **A** | Both conditions are true, so the `if` block prints `Valid`. |
| 10 | **C** | `add()` inserts a single element into a set. |
| 11 | **C** | The function returns `4 * 4`, which is 16. |
| 12 | **C** | The key `'c'` is missing, so `get()` returns its default value, 30. |
| 13 | **A** | `[::-2]` starts at the end and moves backwards by two positions, selecting 4 and 2. |
| 14 | **B** | Integers are immutable, so `x` remains 5. The list is mutable, so `append()` changes `y` to `[1, 2, 10]`. |
| 15 | **B** | The comprehension selects even numbers (2 and 4), then doubles them to produce `[4, 8]`. |

---

## 📚 Concepts Covered

- 🧮 Arithmetic and modulus operators
- 🔤 String methods and character counting
- 📦 Lists, indexing, and slicing
- 🔁 Conditional statements and logical operators
- 🧩 Functions and return values
- 🗂️ Dictionaries and the `get()` method
- 🔹 Sets and set methods
- 🧠 Mutable and immutable objects
- ✨ List comprehension

## 🎯 Scoring Guide

| Score | Performance |
|---|---|
| 13–15 | 🌟 Excellent |
| 10–12 | 👏 Very Good |
| 7–9 | 💪 Keep Practising |
| 0–6 | 📖 Revise Python Fundamentals |

## 🚀 How to Practise

1. Read each question carefully.
2. Predict the output without executing the code.
3. Select one option: A, B, C, or D.
4. Check your answers using the answer key.
5. Review explanations for incorrect answers.
6. Revisit difficult concepts and practise similar problems.

## ⭐ Keep Learning and Coding!

Consistency is the key to mastering Python. Understand the logic behind every output instead of memorising answers.

**Happy Coding! 🐍💻**
