## Source Code:
```
import random

choices = ["rock", "paper", "scissors"]

user_score = 0
computer_score = 0

print("===== ROCK PAPER SCISSORS =====")

while True:
    user = input("\nEnter rock, paper, or scissors: ").lower()

    if user not in choices:
        print("Invalid choice! Try again.")
        continue

    computer = random.choice(choices)

    print("You chose:", user)
    print("Computer chose:", computer)

    if user == computer:
        print("It's a Tie!")
    elif (user == "rock" and computer == "scissors") or \
         (user == "paper" and computer == "rock") or \
         (user == "scissors" and computer == "paper"):
        print("You Win!")
        user_score += 1
    else:
        print("Computer Wins!")
        computer_score += 1

    print("\nCurrent Score")
    print("You      :", user_score)
    print("Computer :", computer_score)

    choice = input("\nPlay again? (yes/no): ").lower()

    if choice != "yes":
        break

print("\n===== FINAL SCORE =====")
print("You      :", user_score)
print("Computer :", computer_score)

if user_score > computer_score:
    print("Congratulations! You are the Overall Winner!")
elif computer_score > user_score:
    print("Computer is the Overall Winner!")
else:
    print("The Match is a Draw!")

print("Thanks for playing!")
```
## OUTPUT:
<img width="1473" height="365" alt="Screenshot 2026-05-30 205604" src="https://github.com/user-attachments/assets/7935a6df-2ea3-4a85-92bd-984416fc3677" />
<img width="1476" height="365" alt="Screenshot 2026-05-30 205759" src="https://github.com/user-attachments/assets/5ef7c799-dcab-49fc-8425-a0ec9ed92ce9" />
