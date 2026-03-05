Personal Introduction Program  
1. Introduction
The Personal Introduction Program is a simple Python application that interacts with the user by asking basic personal questions and displaying a friendly welcome message.
 The main purpose of this program is to help beginners understand how to use input(), variables, and print statements in Python.
This project demonstrates how user input can be collected and used to create a personalized output message.
2. Objective
The objectives of this project are:
To understand how to use the input() function in Python.


To learn how to store data in variables.


To display formatted output using print() and f-strings.


To create a simple interactive program.


3. Tools and Technologies Used
Tool
Purpose
Python
Programming language used to develop the program
VS Code / IDLE
Code editor used to write and run the program
Computer
System used for development and testing


4. System Requirements
Hardware Requirements
Computer or Laptop


Minimum 4 GB RAM


Software Requirements
Python 3.x


Code editor (VS Code / PyCharm / IDLE)


5. Program Description
The program asks the user a few questions such as:
Name


Age


Favorite Hobby


City


Favorite Food


After collecting the information, the program prints a friendly personalized welcome message using the collected data.
This helps beginners understand how user interaction works in Python programs.

6. Algorithm
Step 1: Start the program
 Step 2: Ask the user to enter their name
 Step 3: Ask the user to enter their age
 Step 4: Ask the user to enter their favorite hobby
 Step 5: Ask the user to enter their city
 Step 6: Ask the user to enter their favorite food
 Step 7: Store all responses in variables
 Step 8: Display a personalized welcome message using the collected information
 Step 9: End the program
7. Source Code
# Personal Introduction Program


# Asking the user for details
name = input("What is your name? ")
age = input("How old are you? ")
hobby = input("What is your favorite hobby? ")
city = input("Which city are you from? ")
favorite_food = input("What is your favorite food? ")


# Printing a friendly welcome message
print("\n-----------------------------------")
print(f"🎉 Welcome {name}! 🎉")
print("-----------------------------------")
print(f"You are {age} years old.")
print(f"You are from {city}.")
print(f"You love {hobby} as your hobby.")
print(f"And your favorite food is {favorite_food}.")
print("\nNice to meet you! Hope you have a wonderful day 😊")

8. Sample Output
What is your name? Alex
How old are you? 21
What is your favorite hobby? Coding
Which city are you from? Chennai
What is your favorite food? Pizza

-----------------------------------
🎉 Welcome Alex! 🎉
-----------------------------------
You are 21 years old.
You are from Chennai.
You love Coding as your hobby.
And your favorite food is Pizza.

Nice to meet you! Hope you have a wonderful day 😊
9. Advantages
Easy to understand for beginners


Helps learn Python basics


Demonstrates user interaction


Simple and interactive program


10. Conclusion
The Personal Introduction Program is a beginner-level Python project that demonstrates the use of user input and formatted output. It helps beginners understand how Python programs can interact with users and display personalized messages.

