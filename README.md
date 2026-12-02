print("======================================")
print("          CLOTHING STORE")
print("======================================")

print("\n------------- Menu Card -------------")
print("1. T-Shirt       -------- Rs. 300")
print("2. Shirt         -------- Rs. 500")
print("3. Jeans         -------- Rs. 800")
print("4. Jacket        -------- Rs. 1200")
print("5. Shoes         -------- Rs. 1000")
print("6. Exit")
print("--------------------------------------")

total = 0

while True:

    choice = int(input("\nEnter your choice (1-6): "))

    if choice == 1:
        quantity = int(input("Enter quantity: "))
        total = total + 300 * quantity
        print("T-Shirt added to your choice.")

    elif choice == 2:
        quantity = int(input("Enter quantity: "))
        total = total + 500 * quantity
        print("Shirt added to your choice.")

    elif choice == 3:
        quantity = int(input("Enter quantity: "))
        total = total + 800 * quantity
        print("Jeans added to your choice.")

    elif choice == 4:
        quantity = int(input("Enter quantity: "))
        total = total + 1200 * quantity
        print("Jacket added to your choice.")

    elif choice == 5:
        quantity = int(input("Enter quantity: "))
        total = total + 1000 * quantity
        print("Shoes added to your choice.")

    elif choice == 6:
        break

    else:
        print("Invalid Choice! Please enter choice 1-6.")

print("\n======================================")
print("                 BILL")
print("======================================")
print(f"Total Amount = Rs. {total}")
print("--------------------------------------")
print("       Thank You! Visit Again")
print("======================================")
