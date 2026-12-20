# Multilevel Inheritance Example in Python

This Python project demonstrates the concept of **Multilevel Inheritance** to collect and display the **name**, **age**, and **location** of a person.

## 🎯 Aim

To write a Python program that uses multilevel inheritance to get and display a person’s name, age, and location.

## 🧠 Algorithm

1. **Parent Class**  
   - `__init__(name)` initializes the `name` attribute.  
   - `getName()` returns the `name`.

2. **Child Class (inherits Parent)**  
   - `__init__(name, age)` initializes `name` using `super()` and adds `age`.  
   - `getAge()` returns the `age`.

3. **Grandchild Class (inherits Child)**  
   - `__init__(name, age, location)` initializes `name` and `age` using `super()` and adds `location`.  
   - `getLocation()` returns the `location`.

4. **Input & Output**  
   - Take user input for name, age, and location.  
   - Create an instance of `Grandchild`.  
   - Print all details using class methods.

## Program
<img width="634" height="618" alt="image" src="https://github.com/user-attachments/assets/f96eeb28-a05e-48bb-a875-24e48a5f6b69" />
<img width="697" height="628" alt="image" src="https://github.com/user-attachments/assets/5db2f11b-fe19-4bd4-9d25-1a600a88be1a" />


## Sample Output
<img width="655" height="338" alt="image" src="https://github.com/user-attachments/assets/4d96d96b-7b46-449d-adc8-001a1edea461" />

