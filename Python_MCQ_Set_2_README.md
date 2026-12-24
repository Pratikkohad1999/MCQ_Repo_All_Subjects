# 🐍 Python MCQ – Set 2 (Moderate Level)

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Level](https://img.shields.io/badge/Level-Moderate-orange)
![Questions](https://img.shields.io/badge/Questions-20-green)

A set of 20 multiple-choice questions to test your understanding of core Python concepts. Try each question before opening the answer key.

## 📚 Topics Covered

- Lists, tuples, sets and dictionaries
- Slicing and comprehensions
- Functions, lambdas and closures
- Generators and decorators
- OOP and inheritance
- Exception handling and operators

## 📝 Questions

### Q1. What is the output?
```python
x = [1, 2, 3]
y = x
y.append(4)
print(x)
```
- A) `[1, 2, 3]`
- B) `[1, 2, 3, 4]`
- C) `[4]`
- D) Error

### Q2. What is the output?
```python
def add(a, items=[]):
    items.append(a)
    return items

add(1)
print(add(2))
```
- A) `[2]`
- B) `[1]`
- C) `[1, 2]`
- D) Error

### Q3. What is the output?
```python
print([i * i for i in range(6) if i % 2 == 0])
```
- A) `[0, 4, 16]`
- B) `[1, 9, 25]`
- C) `[0, 4, 16, 36]`
- D) `[4, 16]`

### Q4. What is the output?
```python
s = "Python"
print(s[1:5:2])
```
- A) `yt`
- B) `yh`
- C) `yto`
- D) `Pto`

### Q5. What is the output?
```python
a = (1, [2, 3])
a[1].append(4)
print(a)
```
- A) `TypeError`
- B) `(1, [2, 3])`
- C) `(1, [2, 3, 4])`
- D) `(1, [2, 3], 4)`

### Q6. What is the output?
```python
d = {"a": 1}
print(d.get("b", 0))
```
- A) `None`
- B) `0`
- C) `1`
- D) `KeyError`

### Q7. What is the output?
```python
print(len({1, 2, 2, 3, 1.0, True}))
```
- A) `3`
- B) `4`
- C) `5`
- D) `6`

### Q8. Inside a function, what is the data type of `args` in `*args`?
- A) List
- B) Set
- C) Tuple
- D) Dictionary

### Q9. What is the output?
```python
nums = [1, 2, 3, 4]
print(list(map(lambda x: x * 2, filter(lambda x: x > 2, nums))))
```
- A) `[2, 4, 6, 8]`
- B) `[4, 6, 8]`
- C) `[6, 8]`
- D) `[3, 4]`

### Q10. What is the output?
```python
print(7 // -2, 7 % -2)
```
- A) `-3 1`
- B) `-4 -1`
- C) `-3 -1`
- D) `-4 1`

### Q11. What is the output?
```python
def test():
    try:
        return 1
    finally:
        return 2

print(test())
```
- A) `1`
- B) `2`
- C) `(1, 2)`
- D) `None`

### Q12. What is the output?
```python
g = (x for x in range(3))
print(sum(g), sum(g))
```
- A) `3 3`
- B) `3 0`
- C) `6 0`
- D) Error

### Q13. What is the output?
```python
class Student:
    count = 0

    def __init__(self):
        Student.count += 1

s1 = Student()
s2 = Student()
print(Student.count)
```
- A) `0`
- B) `1`
- C) `2`
- D) Error

### Q14. What is the output?
```python
class A:
    def show(self): return "A"

class B(A):
    def show(self): return "B"

class C(A):
    def show(self): return "C"

class D(B, C):
    pass

print(D().show())
```
- A) `A`
- B) `B`
- C) `C`
- D) Error

### Q15. What is the output?
```python
m = [[0] * 2] * 2
m[0][0] = 1
print(m)
```
- A) `[[1, 0], [0, 0]]`
- B) `[[1, 1], [0, 0]]`
- C) `[[1, 0], [1, 0]]`
- D) `[[1, 1], [1, 1]]`

### Q16. What is the output?
```python
funcs = [lambda: i for i in range(3)]
print([f() for f in funcs])
```
- A) `[0, 1, 2]`
- B) `[2, 2, 2]`
- C) `[3, 3, 3]`
- D) Error

### Q17. What is the output?
```python
print(list(zip([1, 2, 3], "ab")))
```
- A) `[(1, 'a'), (2, 'b')]`
- B) `[(1, 'a'), (2, 'b'), (3, None)]`
- C) `[(1, 'ab'), (2, 'ab')]`
- D) Error

### Q18. What is the output?
```python
nums = [3, 1, 2]
result = nums.sort()
print(result)
```
- A) `[1, 2, 3]`
- B) `[3, 1, 2]`
- C) `None`
- D) Error

### Q19. What is the output?
```python
a = [1, 2]
b = [1, 2]
print(a == b, a is b)
```
- A) `True True`
- B) `True False`
- C) `False True`
- D) `False False`

### Q20. What is the output?
```python
def upper(func):
    def wrapper():
        return func().upper()
    return wrapper

@upper
def greet():
    return "hi"

print(greet())
```
- A) `hi`
- B) `Hi`
- C) `HI`
- D) Error

## ✅ Answer Key

<details>
<summary>Click to view answers</summary>

| Q | Answer | Explanation |
|---|--------|-------------|
| 1 | B | `x` and `y` refer to the same list. |
| 2 | C | The default list is created once and reused. |
| 3 | A | Only 0, 2 and 4 are squared. |
| 4 | B | Picks the characters at index 1 and 3. |
| 5 | C | The list inside a tuple can still be changed. |
| 6 | B | `get()` returns the given default. |
| 7 | A | `1`, `1.0` and `True` are equal, so they count once. |
| 8 | C | `*args` collects arguments into a tuple. |
| 9 | C | Filter keeps 3 and 4, then map doubles them. |
| 10 | B | `//` rounds down, and the remainder takes the divisor's sign. |
| 11 | B | `return` in `finally` overrides the earlier one. |
| 12 | B | A generator can be consumed only once. |
| 13 | C | `count` is shared by the class. |
| 14 | B | Method resolution order is D, B, C, A. |
| 15 | C | Both rows refer to the same inner list. |
| 16 | B | Lambdas look up `i` when called, and it is then 2. |
| 17 | A | `zip` stops at the shortest input. |
| 18 | C | `sort()` changes the list in place and returns `None`. |
| 19 | B | Same values, but different objects. |
| 20 | C | The decorator converts the result to uppercase. |

</details>

## 🏆 Score Guide

| Score | Level |
|-------|-------|
| 17–20 | Excellent |
| 12–16 | Good |
| 7–11 | Needs practice |
| 0–6 | Revise the basics |

## 🚀 How to Use

1. Write down your answers to all 20 questions.
2. Open the answer key and check your score.
3. Run the code for any question you got wrong.

⭐ If you found this helpful, consider starring the repository.
