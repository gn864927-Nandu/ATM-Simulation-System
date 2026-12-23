# ATM-Simulation-System

# ATM Simulation System

balance = 5000
pin = 1234

print("===== WELCOME TO ATM =====")

entered_pin = int(input("Enter your ATM PIN: "))

if entered_pin == pin:

    while True:
        print("\n===== ATM MENU =====")
        print("1. Check Balance")
        print("2. Deposit Money")
        print("3. Withdraw Money")
        print("4. Exit")

        choice = int(input("Enter your choice: "))

        if choice == 1:
            print("Your Balance is:", balance)

        elif choice == 2:
            amount = float(input("Enter deposit amount: "))

            if amount > 0:
                balance += amount
                print("Amount deposited successfully!")
                print("Updated Balance:", balance)
            else:
                print("Enter a valid amount!")

        elif choice == 3:
            amount = float(input("Enter withdrawal amount: "))

            if amount <= 0:
                print("Enter a valid amount!")
            elif amount <= balance:
                balance -= amount
                print("Please collect your cash.")
                print("Remaining Balance:", balance)
            else:
                print("Insufficient Balance!")

        elif choice == 4:
            print("Thank you for using ATM!")
            break

        else:
            print("Invalid Choice! Try again.")

else:
    print("Incorrect PIN! Access Denied.")

