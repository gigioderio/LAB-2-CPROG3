
# Part 1: Simple Calculator (Addition only)
print(" ---simple addition")
num1 = float(input("Enter first number: "))
num2 = float(input("Enter second number: "))
print("Sum:", num1 + num2)

# Part 2: Average of Two Numbers
print("---main value")
num3 = float(input("Enter another number: "))
num4 = float(input("Enter another number: "))
average = (num3 + num4) / 2
print("Average:", average)

# Part 3: Pass or Fail
print("---academic standing")
grade = float(input("Enter your grade: "))
if grade >= 75:
    print("Result: PASS")
else:
    print("Result: FAIL")
