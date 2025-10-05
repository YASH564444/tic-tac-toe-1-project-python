# tic-tac-toe-1-project-python
A Tic Tac Toe game using Tkinter is a graphical version of the classic Tic Tac Toe game where two players alternate turns to place their marks (X and O) on a 3x3 grid of buttons. The game interface is built with Python’s Tkinter library, providing a simple and interactive GUI.
import tkinter as tk
from tkinter import messagebox

# Create main window
root = tk.Tk()
root.title("Tic Tac Toe")

# Global variables
player = "X"
board = [""] * 9

# Button click function
def on_click(index):
    global player

    if buttons[index]["text"] == "" and check_winner() is False:
        buttons[index]["text"] = player
        board[index] = player

        if check_winner():
            messagebox.showinfo("Game Over", f"Player {player} wins!")
            reset_game()
        elif "" not in board:
            messagebox.showinfo("Game Over", "It's a draw!")
            reset_game()
        else:
            player = "O" if player == "X" else "X"

# Check for winner
def check_winner():
    win_conditions = [
        [0, 1, 2], [3, 4, 5], [6, 7, 8],  # rows
        [0, 3, 6], [1, 4, 7], [2, 5, 8],  # columns
        [0, 4, 8], [2, 4, 6]              # diagonals
    ]
    for cond in win_conditions:
        if board[cond[0]] == board[cond[1]] == board[cond[2]] != "":
            return True
    return False

# Reset the game
def reset_game():
    global board, player
    board = [""] * 9
    player = "X"
    for button in buttons:
        button["text"] = ""

# Create buttons
buttons = []
for i in range(9):
    btn = tk.Button(root, text="", font=('Arial', 32), width=5, height=2,
                    command=lambda i=i: on_click(i))
    btn.grid(row=i // 3, column=i % 3)
    buttons.append(btn)

# Run the app
root.mainloop()
