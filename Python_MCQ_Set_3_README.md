# 🐍 Python MCQ Practice – Set 3

![Python](https://img.shields.io/badge/Language-Python-blue?logo=python&logoColor=white)
![Level](https://img.shields.io/badge/Level-Easy%20to%20Hard-orange)
![Questions](https://img.shields.io/badge/Questions-15-success)
![Status](https://img.shields.io/badge/Type-Practice%20Test-informational)

Welcome to **Python MCQ Practice – Set 3**! This practice set is designed to strengthen Python fundamentals through concept-based and output-based multiple-choice questions.

## 📌 Test Overview

| Difficulty | Number of Questions |
|---|---:|
| 🟢 Easy | 5 |
| 🔵 Moderate | 8 |
| 🔴 Hard | 2 |
| **Total** | **15** |

- **Total Marks:** 15
- **Marks per Question:** 1
- **Suggested approach:** Try answering each question before running the code.

---

## 🟢 Easy Level

### Q1. What will be the output?

```python
print(10 + 5 * 2)
```

- A. `30`
- B. `20`
- C. `25`
- D. `15`

### Q2. Which of the following is a valid Python variable name?

- A. `2name`
- B. `my-name`
- C. `my_name`
- D. `class`

### Q3. What will be the output?

```python
x = 'Python'
print(len(x))
```

- A. `5`
- B. `6`
- C. `7`
- D. Error

### Q4. Which data structure does **not** allow duplicate elements?

- A. List
- B. Tuple
- C. Set
- D. String

### Q5. What will be the output?

```python
print(bool(''))
```

- A. `True`
- B. `False`
- C. `None`
- D. Error

---

## 🔵 Moderate Level

### Q6. What will be the output?

```python
x = [1, 2, 3, 4]
print(x[1:])
```

- A. `[1, 2, 3, 4]`
- B. `[2, 3, 4]`
- C. `[1, 2, 3]`
- D. `[2, 3]`

### Q7. What will be the output?

```python
for i in range(1, 6, 2):
    print(i, end=' ')
```

- A. `1 2 3 4 5`
- B. `1 3 5`
- C. `2 4 6`
- D. `1 3 5 7`

### Q8. What will be the output?

```python
a = [10, 20, 30]
a.append([40, 50])
print(len(a))
```

- A. `3`
- B. `4`
- C. `5`
- D. Error

### Q9. Which keyword is used to return a value from a function?

- A. `print`
- B. `break`
- C. `return`
- D. `continue`

### Q10. What will be the output?

```python
x = {1, 2, 2, 3, 3}
print(len(x))
```

- A. `5`
- B. `3`
- C. `4`
- D. `2`

### Q11. What will be the output?

```python
a = 10
b = 20
a, b = b, a
print(a, b)
```

- A. `10 20`
- B. `20 10`
- C. `10 10`
- D. `20 20`

### Q12. Which statement correctly handles multiple exception types?

- A. `except ValueError, TypeError:`
- B. `except (ValueError, TypeError):`
- C. `catch ValueError or TypeError:`
- D. `handle ValueError, TypeError:`

### Q13. What will be the output?

```python
def add(a, b=5):
    return a + b

print(add(10))
```

- A. `10`
- B. `5`
- C. `15`
- D. Error

---

## 🔴 Hard Level

### Q14. What will be the output?

```python
x = [1, 2, 3]
y = x.copy()
y.append(4)
print(len(x), len(y))
```

- A. `4 4`
- B. `3 4`
- C. `3 3`
- D. `4 3`

### Q15. What will be the output?

```python
def func(a, result=[]):
    result.append(a)
    return result

print(func(1))
print(func(2))
```

- A. `[1]` then `[2]`
- B. `[1]` then `[1, 2]`
- C. `[1, 2]` then `[1, 2]`
- D. Error

---

## ✅ Answer Key & Explanations

Try all questions before checking this section.

| Question | Correct Answer | Explanation |
|---|---|---|
| 1 | **B** | Multiplication has higher precedence than addition: `10 + (5 * 2) = 20`. |
| 2 | **C** | `my_name` is valid. Names cannot start with a digit, contain a hyphen, or use a reserved keyword. |
| 3 | **B** | The string `Python` contains 6 characters. |
| 4 | **C** | A set stores unique elements and removes duplicates. |
| 5 | **B** | An empty string is a falsy value, so `bool('')` returns `False`. |
| 6 | **B** | Slicing from index 1 to the end returns `[2, 3, 4]`. |
| 7 | **B** | `range(1, 6, 2)` generates 1, 3, and 5. The stop value 6 is excluded. |
| 8 | **B** | `append()` adds `[40, 50]` as one element, so the outer list has 4 elements. |
| 9 | **C** | `return` sends a value back from a function. |
| 10 | **B** | A set removes duplicates, leaving `{1, 2, 3}`. |
| 11 | **B** | Multiple assignment swaps the values of `a` and `b`. |
| 12 | **B** | Multiple exception classes can be grouped in a tuple in an `except` clause. |
| 13 | **C** | The default value of `b` is 5, so `add(10)` returns 15. |
| 14 | **B** | `copy()` creates a separate shallow copy. Appending to `y` does not change `x`. |
| 15 | **B** | A mutable default argument is created once when the function is defined and reused across calls. The same list is modified by both calls. |

---

## 📚 Topics Covered

- 🧮 Arithmetic operators and operator precedence
- 🏷️ Python variables and naming rules
- 🔤 Strings and built-in functions
- 📦 Lists, sets, and list slicing
- 🔁 Loops and `range()`
- 🧩 Functions and default arguments
- 🔄 Multiple assignment and copying lists
- ⚠️ Exception handling
- 🧠 Mutable default arguments

## 🎯 Suggested Scoring Guide

| Score | Performance |
|---|---|
| 13–15 | 🌟 Excellent |
| 10–12 | 👏 Very Good |
| 7–9 | 💪 Keep Practising |
| 0–6 | 📖 Revise Python Basics |

## 🚀 How to Use This Practice Set

1. Read each question carefully.
2. Predict the output before executing any code.
3. Select one answer from A, B, C, or D.
4. Check your answers using the answer key.
5. Review the explanations for incorrect answers.
6. Practise similar questions to improve your understanding.

## ⭐ Keep Learning!

Consistency is the key to mastering Python. Practise regularly, understand the logic behind each output, and keep improving your problem-solving skills.

**Happy Coding! 🐍💻**
