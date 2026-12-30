# 🐍 Python MCQ Practice – Set 5

> **Tagline:** Test your Python fundamentals, sharpen your logic, and challenge yourself with tricky output-based questions! 🚀

![Python](https://img.shields.io/badge/Python-Practice-blue?logo=python)
![Level](https://img.shields.io/badge/Level-Easy%20to%20Hard-orange)
![Questions](https://img.shields.io/badge/Questions-15-success)

## 📌 Instructions
- Choose the **one correct option** for each question.
- Try answering all questions before checking the answer key.
- Questions 1–5 are Easy, 6–11 are Moderate, and 12–15 are Hard.

## 📝 Questions

### 1. [Easy] What is the output of `print(7 // 2)`?

- A) 3.5
- B) 3
- C) 4
- D) 1

### 2. [Easy] Which of the following creates an empty dictionary?

- A) `[]`
- B) `()`
- C) `{}`
- D) `set()`

### 3. [Easy] What is the output of `print(len('Python'))`?

- A) 5
- B) 6
- C) 7
- D) Error

### 4. [Easy] Which keyword is used to define a function in Python?

- A) `function`
- B) `define`
- C) `def`
- D) `fun`

### 5. [Easy] What is the output of `print(bool([]))`?

- A) True
- B) False
- C) None
- D) Error

### 6. [Moderate] What is the output of `nums = [10, 20, 30]; print(nums[-1])`?

- A) 10
- B) 20
- C) 30
- D) Error

### 7. [Moderate] What does `list(range(2, 10, 3))` return?

- A) `[2, 5, 8]`
- B) `[2, 5, 8, 10]`
- C) `[3, 6, 9]`
- D) `[2, 3, 4, 5, 6, 7, 8, 9]`

### 8. [Moderate] What is the output of `x = [1, 2]; x.append([3, 4]); print(len(x))`?

- A) 2
- B) 3
- C) 4
- D) Error

### 9. [Moderate] Which statement correctly checks whether key `'name'` exists in dictionary `person`?

- A) `'name' in person`
- B) `person.has('name')`
- C) `person == 'name'`
- D) `person.contains('name')`

### 10. [Moderate] What is the output of `print('banana'.replace('a', 'o', 2))`?

- A) `bonono`
- B) `bonana`
- C) `banana`
- D) `bonano`

### 11. [Moderate] What is the output of `print([n * 2 for n in range(4) if n % 2 == 0])`?

- A) `[0, 2, 4, 6]`
- B) `[0, 4]`
- C) `[2, 4]`
- D) `[0, 2]`

### 12. [Hard] What is printed by this code? `a = [1, 2]; b = a; b += [3]; print(a)`

- A) `[1, 2]`
- B) `[1, 2, 3]`
- C) `[3]`
- D) Error

### 13. [Hard] What is the output? `def f(x, items=[]):\n    items.append(x)\n    return items\nprint(f(1)); print(f(2))`

- A) `[1]` then `[2]`
- B) `[1]` then `[1, 2]`
- C) `[1, 2]` then `[1, 2]`
- D) Error

### 14. [Hard] What is the output of `print({1, 2, 2, 3} == {3, 2, 1})`?

- A) True
- B) False
- C) None
- D) TypeError

### 15. [Hard] What is the output of `try:\n    print(10 / 0)\nexcept ZeroDivisionError:\n    print('Cannot divide')\nfinally:\n    print('Finished')`?

- A) `Cannot divide` only
- B) `Finished` only
- C) `Cannot divide` then `Finished`
- D) Program stops before printing

## ✅ Answer Key

| Question | Answer | Level |
|---:|:---:|---|
| 1 | **B** | Easy |
| 2 | **C** | Easy |
| 3 | **B** | Easy |
| 4 | **C** | Easy |
| 5 | **B** | Easy |
| 6 | **C** | Moderate |
| 7 | **A** | Moderate |
| 8 | **B** | Moderate |
| 9 | **A** | Moderate |
| 10 | **B** | Moderate |
| 11 | **B** | Moderate |
| 12 | **B** | Hard |
| 13 | **B** | Hard |
| 14 | **A** | Hard |
| 15 | **C** | Hard |

## 💡 Explanations

1. **Answer: B** — `//` performs floor division, so 7 // 2 gives 3.
2. **Answer: C** — `{}` creates an empty dictionary. Use `set()` to create an empty set.
3. **Answer: B** — The string 'Python' contains six characters.
4. **Answer: C** — Python functions are defined using the `def` keyword.
5. **Answer: B** — An empty list is considered falsy in Python.
6. **Answer: C** — Index `-1` accesses the last element of a list.
7. **Answer: A** — `range(start, stop, step)` starts at 2, increases by 3, and stops before 10.
8. **Answer: B** — `append()` adds its argument as one item, so the list becomes `[1, 2, [3, 4]]`.
9. **Answer: A** — The `in` operator checks whether a key exists in a dictionary.
10. **Answer: B** — The third argument limits replacement to the first two matches: `bonana`.
11. **Answer: B** — The condition keeps 0 and 2; multiplying each by 2 produces `[0, 4]`.
12. **Answer: B** — `b` and `a` refer to the same list. `+=` extends that list in place.
13. **Answer: B** — A default mutable list is created once when the function is defined, so the second call reuses the list.
14. **Answer: A** — Sets remove duplicates and are unordered; equality compares their elements.
15. **Answer: C** — The matching `except` block handles division by zero, and `finally` executes afterward.

## 🎯 Score Guide

| Score | Performance |
|---:|---|
| 13–15 | 🏆 Excellent! |
| 10–12 | 🌟 Very good! |
| 7–9 | 👍 Good effort; revise a few topics. |
| 0–6 | 📚 Review the basics and try again. |

## 📚 Topics Covered
- Python operators and data types
- Strings, lists, dictionaries, and sets
- Indexing and slicing
- `range()` and list comprehensions
- Functions and default arguments
- Mutability and object references
- Exception handling (`try`, `except`, `finally`)

**Keep practicing!** Consistency is the key to becoming confident in Python. 💻🔥
