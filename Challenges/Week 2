#pizza store

print("Welcome to PizzaFire24")
user_name = input("Please enter your name: ")
print(f"Hello {user_name}, welcome to the Python Pizza Paradise!")
print("Our choices today are \n1) Veggie Delight \n2) BBQ Chicken \n3) Hawaiian ")
total_pizzas = 0

#pizza selection
while True:
    user_choice = input("Which pizza would you like? (input the name) ").lower()

#not on menu
    if user_choice != 'veggie delight' and user_choice != 'bbq chicken' and user_choice != 'hawaiian':
        print("Sorry, we only offer Veggie Delight, BBQ Chicken, or Hawaiian. Please choose again.")
        continue

#total pizzas
    total_pizzas += 1


#order more
    order_more = input("Would you like to order more? ").lower()
    while order_more != 'no' and order_more != 'yes':
        print("Please answer with 'yes' or 'no' only.")

    if order_more == "no":
        print(f"Thank you {user_name}. You have ordered {total_pizzas} pizzas. Your order will be ready in 20 minutes!")
        break