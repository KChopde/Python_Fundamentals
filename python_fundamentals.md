# Python Fundamentals (Quick Reference)

This is a concise, interview/DSA-friendly cheat sheet of Python fundamentals.

---

## 1) Variables & Types
```python
x = 10           # int
y = 3.5          # float
name = "Kanchan" # str
ok = True        # bool
z = None         # NoneType
```

- Python is **dynamically typed**.
- Check type with `type(x)`.

---

## 2) Input / Output
```python
print("Hello", 5)
s = input("Enter: ")   # always returns str
n = int(s)             # convert to int
```

Common conversions: `int()`, `float()`, `str()`, `list()`.

---

## 3) Operators
- Arithmetic: `+  -  *  /  //  %  **`
- Comparison: `==  !=  <  <=  >  >=`
- Boolean: `and  or  not`
- Bitwise (DSA): `&  |  ^  ~  <<  >>`

```python
5 // 2  # 2
5 / 2   # 2.5
2 ** 5  # 32
```

---

## 4) Conditionals
```python
if x > 0:
    print("pos")
elif x == 0:
    print("zero")
else:
    print("neg")
```

Ternary:
```python
ans = "yes" if x > 0 else "no"
```

---

## 5) Loops
### for-loop
```python
for i in range(5):   # 0..4
    print(i)
```

### while-loop
```python
i = 0
while i < 5:
    i += 1
```

Loop control:
```python
break
continue
```

---

## 6) Core Data Structures

### List (dynamic array)
```python
a = [1, 2, 3]
a.append(4)
a.pop()         # remove last
a[0], a[-1]     # indexing
a[1:3]          # slicing
```

### Tuple (immutable)
```python
t = (1, 2)
```

### String (immutable)
```python
s = "abcd"
s[1]        # 'b'
s[::-1]     # reverse
"ab" + "cd" # concat
```

### Set (unique elements)
```python
st = {1, 2, 2}  # {1, 2}
st.add(3)
1 in st
```

### Dict (hash map)
```python
mp = {"a": 1}
mp["b"] = 2
mp.get("c", 0)          # safe access
for k, v in mp.items():
    print(k, v)
```

---

## 7) Functions
```python
def add(a, b=0):
    return a + b

def f(*args, **kwargs):
    pass
```

Lambda:
```python
key_fn = lambda x: x[1]
```

---

## 8) Common Built-ins
```python
len(a), sum(a), min(a), max(a)
sorted(a)              # returns new list
a.sort()               # in-place
enumerate(a)
zip(a, b)
```

---

## 9) List Comprehensions
```python
nums = [1, 2, 3, 4, 5, 6]
sq_even = [x*x for x in nums if x % 2 == 0]
```

---

## 10) Exception Handling
```python
try:
    x = int("12a")
except ValueError:
    x = 0
finally:
    pass
```

---

## 11) OOP Basics
```python
class Node:
    def __init__(self, val):
        self.val = val
```

---

## 12) Imports
```python
import math
from collections import deque, Counter, defaultdict
import heapq
```

---

## 13) DSA Must-Know Tools

### deque (queue / BFS)
```python
from collections import deque
q = deque([1, 2])
q.append(3)
q.popleft()
```

### Counter (frequency)
```python
from collections import Counter
cnt = Counter("aab")
cnt["a"]  # 2
```

### defaultdict (avoid key errors)
```python
from collections import defaultdict
g = defaultdict(list)
g[1].append(2)
```

### heapq (min-heap)
```python
import heapq
h = []
heapq.heappush(h, 5)
heapq.heappush(h, 2)
heapq.heappop(h)  # 2
```

---

## 14) Time Complexity Intuition (Python)
- `list.append(x)` / `list.pop()` (end): **O(1)** amortized  
- `list.insert(0, x)` / `list.pop(0)`: **O(n)**  
- `dict` / `set` get/add: **O(1)** average  
- `sorted(list)`: **O(n log n)**  

---

## Handy One-Liners
```python
# reverse list
a[::-1]

# frequency map
from collections import Counter
Counter(a)

# iterate with index
for i, val in enumerate(a):
    ...

# swap
x, y = y, x
```
