# 🐍 Python MCQ Practice – Set 5

> **Test your Python knowledge with 15 multiple-choice questions!**  
> Difficulty: 10 Easy–Moderate + 5 Hard

![Python](https://img.shields.io/badge/Python-Practice-blue?logo=python&logoColor=white)
![Questions](https://img.shields.io/badge/Questions-15-orange)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy%20to%20Hard-success)
![Score](https://img.shields.io/badge/Practice%20Score-15%2F15-brightgreen)

## 📌 Topics Covered

- Python basics and operators
- Strings and slicing
- Lists and tuples
- Dictionaries and sets
- Loops and control statements
- Functions and default arguments
- List comprehension
- Recursion
- Object references and copying

---

## 🟢 Easy to Moderate Questions (Q1–Q10)

### Q1. What will be the output?

```python
x = 10
y = 3
print(x // y)
```

- A) `3.33`
- B) `3`
- C) `4`
- D) `1`

### Q2. Which keyword is used to define a function in Python?

- A) `function`
- B) `define`
- C) `def`
- D) `fun`

### Q3. What will be the output?

```python
name = "Python"
print(name[1:4])
```

- A) `Pyt`
- B) `yth`
- C) `tho`
- D) `ytho`

### Q4. Which method removes the last element from a list by default?

- A) `remove()`
- B) `delete()`
- C) `pop()`
- D) `clear()`

### Q5. What is the output?

```python
numbers = [10, 20, 30]
numbers.insert(1, 15)
print(numbers)
```

- A) `[10, 20, 15, 30]`
- B) `[10, 15, 20, 30]`
- C) `[15, 10, 20, 30]`
- D) `[10, 20, 30, 15]`

### Q6. Which data type stores key-value pairs?

- A) List
- B) Tuple
- C) Dictionary
- D) Set

### Q7. What will be the output?

```python
for i in range(2, 8, 2):
    print(i, end=" ")
```

- A) `2 3 4 5 6 7`
- B) `2 4 6`
- C) `2 4 6 8`
- D) `2 6 8`

### Q8. What does the `break` statement do?

- A) Skips the current iteration
- B) Stops the loop completely
- C) Restarts the loop
- D) Pauses the program

### Q9. What will be the output?

```python
a = [1, 2, 3]
b = a
b.append(4)

print(a)
```

- A) `[1, 2, 3]`
- B) `[4]`
- C) `[1, 2, 3, 4]`
- D) Error

### Q10. Which statement is correct about tuples?

- A) Tuples are mutable
- B) Tuples cannot contain duplicate values
- C) Tuples are immutable
- D) Tuples can only store integers

---

## 🔴 Hard Questions (Q11–Q15)

### Q11. What will be the output?

```python
x = [1, 2, 3]
y = x.copy()

y.append(4)

print(x)
print(y)
```

- A) `[1, 2, 3, 4]` and `[1, 2, 3, 4]`
- B) `[1, 2, 3]` and `[1, 2, 3, 4]`
- C) `[1, 2, 3]` and `[1, 2, 3]`
- D) Error

### Q12. What will be the output?

```python
def calculate(a, b=5):
    return a * b

print(calculate(4))
```

- A) `4`
- B) `5`
- C) `9`
- D) `20`

### Q13. What will be printed?

```python
numbers = [1, 2, 3, 4, 5]

result = [x**2 for x in numbers if x % 2 == 0]

print(result)
```

- A) `[1, 9, 25]`
- B) `[4, 16]`
- C) `[2, 4]`
- D) `[1, 4, 9, 16, 25]`

### Q14. What will be the output?

```python
def add_item(item, items=[]):
    items.append(item)
    return items

print(add_item(1))
print(add_item(2))
print(add_item(3))
```

- A)
  ```text
  [1]
  [2]
  [3]
  ```
- B)
  ```text
  [1]
  [1, 2]
  [1, 2, 3]
  ```
- C)
  ```text
  [1, 2, 3]
  [1, 2, 3]
  [1, 2, 3]
  ```
- D) Error

### Q15. What will be the output?

```python
def mystery(n):
    if n <= 1:
        return 1
    return n * mystery(n - 1)

print(mystery(4))
```

- A) `10`
- B) `16`
- C) `24`
- D) `120`

---

## ✅ Answer Key

| Question | Correct Answer | Concept |
|---|---|---|
| Q1 | B | Floor division |
| Q2 | C | Function definition |
| Q3 | B | String slicing |
| Q4 | C | List `pop()` |
| Q5 | B | List `insert()` |
| Q6 | C | Dictionary |
| Q7 | B | `range()` |
| Q8 | B | `break` statement |
| Q9 | C | List references |
| Q10 | C | Tuple immutability |
| Q11 | B | List copying |
| Q12 | D | Default arguments |
| Q13 | B | List comprehension |
| Q14 | B | Mutable default argument |
| Q15 | C | Recursion / factorial |

---

## 📖 Explanations

### Q1. Floor Division (`//`)

```python
print(10 // 3)
```

**Output:** `3`

Floor division returns the quotient rounded down to the nearest whole number. In this example, `10 / 3` is approximately `3.33`, while `10 // 3` is `3`.

### Q2. Function Definition (`def`)

```python
def greet():
    print("Hello")
```

**Answer:** C) `def`

The `def` keyword is used to define a function in Python.

### Q3. String Slicing

```python
name = "Python"
print(name[1:4])
```

**Output:** `yth`

Python indexing starts at `0`. The slice includes index `1` and stops before index `4`.

### Q4. List `pop()`

```python
numbers = [10, 20, 30]
numbers.pop()
print(numbers)
```

**Output:** `[10, 20]`

By default, `pop()` removes and returns the last item in a list. You can also pass an index to remove an item at a particular position.

### Q5. List `insert()`

```python
numbers = [10, 20, 30]
numbers.insert(1, 15)
print(numbers)
```

**Output:** `[10, 15, 20, 30]`

The syntax is `list.insert(index, value)`. The value `15` is inserted at index `1`.

### Q6. Dictionary

A dictionary stores information as key-value pairs.

```python
student = {"name": "Rahul", "age": 25}
```

Here, `"name"` and `"age"` are keys, while `"Rahul"` and `25` are values.

### Q7. `range()` Function

```python
for i in range(2, 8, 2):
    print(i, end=" ")
```

**Output:** `2 4 6`

`range(start, stop, step)` starts at `2`, increases by `2`, and stops before `8`.

### Q8. `break` Statement

The `break` statement immediately terminates the loop.

```python
for i in range(1, 6):
    if i == 3:
        break
    print(i)
```

**Output:**

```text
1
2
```

Note: `continue` skips the current iteration; `break` exits the loop.

### Q9. List References

```python
a = [1, 2, 3]
b = a
b.append(4)
print(a)
```

**Output:** `[1, 2, 3, 4]`

The assignment `b = a` does not create a new list. Both variables refer to the same list object. Therefore, modifying the list through `b` is visible through `a`.

### Q10. Tuple Immutability

```python
numbers = (10, 20, 30)
```

**Answer:** Tuples are immutable.

Immutable means that the elements of a tuple cannot be reassigned after the tuple is created. Tuples can contain duplicate values and different data types.

### Q11. List Copying

```python
x = [1, 2, 3]
y = x.copy()
y.append(4)

print(x)
print(y)
```

**Output:**

```text
[1, 2, 3]
[1, 2, 3, 4]
```

`copy()` creates a separate shallow copy of the list. Appending an item to `y` does not add it to `x`.

### Q12. Default Function Arguments

```python
def calculate(a, b=5):
    return a * b

print(calculate(4))
```

**Output:** `20`

- `a = 4`
- `b = 5` because no second argument was supplied
- `4 * 5 = 20`

### Q13. List Comprehension

```python
numbers = [1, 2, 3, 4, 5]
result = [x**2 for x in numbers if x % 2 == 0]
print(result)
```

**Output:** `[4, 16]`

The condition `x % 2 == 0` selects even numbers. Then `x**2` squares each selected number.

- `2 ** 2 = 4`
- `4 ** 2 = 16`

### Q14. Mutable Default Argument

```python
def add_item(item, items=[]):
    items.append(item)
    return items
```

**Output:**

```text
[1]
[1, 2]
[1, 2, 3]
```

Python evaluates a default argument once when the function is defined. The same list is reused across calls, so values accumulate.

**Safer approach:**

```python
def add_item(item, items=None):
    if items is None:
        items = []

    items.append(item)
    return items
```

Using `None` and creating a new list inside the function avoids unintentionally sharing the same mutable default list.

### Q15. Recursion and Factorial

```python
def mystery(n):
    if n <= 1:
        return 1
    return n * mystery(n - 1)

print(mystery(4))
```

**Output:** `24`

The function calls itself. This is called recursion.

Step-by-step:

```text
mystery(4)
= 4 * mystery(3)
= 4 * 3 * mystery(2)
= 4 * 3 * 2 * mystery(1)
= 4 * 3 * 2 * 1
= 24
```

This calculates the factorial of `4`, written as `4!`.

---

## 🏆 Practice Result

**My score: 15/15 (100%) 🎉**

I answered all 15 questions correctly, including all 5 hard questions.

| Difficulty | Questions | Correct |
|---|---:|---:|
| Easy–Moderate | 10 | 10 |
| Hard | 5 | 5 |
| **Total** | **15** | **15** |

## 💡 Key Learning Takeaways

1. Understand the difference between `/` and `//`.
2. Practise string slicing and indexing.
3. Know how list methods such as `insert()`, `pop()`, and `copy()` work.
4. Understand the difference between assigning a reference and making a copy.
5. Learn how default arguments behave in functions.
6. Practise list comprehensions.
7. Understand recursion and factorial calculations.

## 🚀 How to Use This Repository

1. Read each question carefully.
2. Try to solve it before checking the answer key.
3. Run the code snippets in Python to verify your understanding.
4. Read the explanations for concepts you find difficult.
5. Repeat the quiz later to check your progress.

---

⭐ **Keep practising and keep improving your Python skills!**

#Python #PythonProgramming #PythonMCQ #CodingPractice #LearnPython #DataScience
