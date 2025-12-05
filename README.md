# Krishna-
Python code for finding area with class
class calculator:
    def __init__(self,square,cube,root):
        self.square = square
        self.cube = cube
        self.root = root
a = int(input("Enter number to find square: "))
b = int(input("Enter number to find cube: "))   
c = int(input("Enter number to find root: "))
cal = calculator(a**2,b**3,c**0.5)
print("Square:",cal.square)
