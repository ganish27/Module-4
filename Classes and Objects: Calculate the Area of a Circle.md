# Classes and Objects in Python: Calculate the Area of a Circle

## 🎯 Aim
To write a Python program that calculates the **area of a circle** based on the radius provided by the user. This program uses a class named `cse` and a method `mech` to perform the calculation.

## 🧠 Algorithm
1. **Get user input**: Take the radius of the circle as input from the user.
2. **Define the class**: Create a class named `cse`.
3. **Define the method**: Inside the class, define the method `mech` to calculate the area of the circle using the formula:  
   Area = pi *r^2 
4. **Execute the program**: Create an object of the class and call the method with the radius value.

## 🧾 Program
```
class cse:
    def mech(self, r):
        area = 3.14 * r * r
        print("Area of the circle:", area)

radius = float(input())
obj = cse()
obj.mech(radius)
```
## Output
<img width="652" height="91" alt="739535981-5c8e96ee-f375-4900-9be0-652c94eb5f25" src="https://github.com/user-attachments/assets/22c9bb17-3d63-49f4-a546-9734048316a1" />

## Result
The Python program to calculate the area of a circle using a class cse and method mech was executed successfully.
