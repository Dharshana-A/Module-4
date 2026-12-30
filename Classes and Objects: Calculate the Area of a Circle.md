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
```python
class cse:
    def mech(self, r):
        area = 3.14 * r * r
        print("Area of Circle:", area)

radius = float(input("Enter radius: "))

obj = cse()
obj.mech(radius)
```
## Output
<img width="220" height="69" alt="596689064-c3e5d988-1b6d-46a2-b2cb-81c23ed0b7ba" src="https://github.com/user-attachments/assets/9d156368-0159-4d95-8dc3-6328e8b1091c" />

## Result
Thus, the Python program to calculate the area of a circle using a class cse and method mech was executed successfully and the output was verified.
