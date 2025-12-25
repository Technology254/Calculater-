# Calculater-
Basic add,subtract,multiply,divide. No external libs just run python.py.
def calc():
    a = float(input("Enter first number: "))
    b = float(input("Enter second number: "))
    op = input("Operation (+, -, *, /): ")

    if op == "+":   res = a + b
    elif op == "-": res = a - b
    elif op == "*": res = a * b
    elif op == "/": res = a / b if b != 0 else "Error: divide by zero"
    else:           res = "Invalid operation"

    print("Result:", res)

if __name__ == "__main__":
    calc()
