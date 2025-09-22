# Calculator-CLI-APP
“A simple command-line calculator built in Python as part of my internship task.”


while True:
    try:
        num1 = float(input("Enter first number: "))
        num2 = float(input("Enter second number: "))
        oper = input("Enter the operator (+, -, *, /) or 'x' to exit: ")

        if oper == '+':
            print("Result:", num1 + num2)
        elif oper == '-':
            print("Result:", num1 - num2)
        elif oper == '*':
            print("Result:", num1 * num2)
        elif oper == '/':
            if num2 == 0:
                print("Error! Division by zero.")
            else:
                print("Result:", num1 / num2)
        elif oper.lower() == 'x':
            print("Exiting... Goodbye!")
            break
        else:
            print("Invalid operator. Try again.")

    except ValueError:
        print("Invalid input! Please enter numbers only.")