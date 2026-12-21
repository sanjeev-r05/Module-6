# # 🐍 Python OOP: Polymorphism with Classes

## 🎯 AIM

To create two specific classes — `Beans` and `Mango`. Then, create a **generic function** that can accept any object and determine its **type** (Fruit or Vegetable) and **color**, using polymorphism.

---

## 🧠 ALGORITHM

1. **Create Class `Beans`**:
   - Define `type()` method that prints `"Vegetable"`.
   - Define `color()` method that prints `"Green"`.

2. **Create Class `Mango`**:
   - Define `type()` method that prints `"Fruit"`.
   - Define `color()` method that prints `"Yellow"`.

3. **Define Generic Function `func(obj)`**:
   - Call `obj.type()` and `obj.color()` — this works with both `Beans` and `Mango` objects, showcasing **polymorphism**.

4. **Create Objects**:
   - Instantiate `Beans` and `Mango`.
   - Pass them to `func()` and execute the program.

---

## 💻 Program
```
class A:
    def __init__(self,value):
        self.value=value
    def __lt__(self,other):
        return self.value<other.value
ob1=A(20)
ob2=A(10)
if ob1<ob2:
    print("True")
else:
    print("False")
```
    
## Output

<img width="568" height="207" alt="503654962-435cfcbb-a0ee-4e2c-9e45-8093531d5ba5 (1)" src="https://github.com/user-attachments/assets/fdb158a9-a1f0-4c32-869f-d7a7c5c442ed" />

## Result
Thus the python program is executed successfully.
