<h1>ExpNo 7 : Implement Alpha-beta pruning of Minimax Search Algorithm for a Simple TIC-TAC-TOE game</h1> 
<h3>Name: POPURI SAHITHYA       </h3>
<h3>Register Number: 212225240106           </h3>
<H3>Aim:</H3>
<p>
Implement Alpha-beta pruning of Minimax Search Algorithm for a Simple TIC-TAC-TOE game
</p>
<h1>GOALS of Alpha-Beta Pruning in MiniMax Search Algorithm</h1>

<h3>Improve the decision-making efficiency of the computer player by reducing the number of evaluated nodes in the game tree.</h3>
<h3>Tic-Tac-Toe game implementation incorporating the Alpha-Beta pruning and the Minimax algorithm with Python Code.</h3>
<h1>IMPLEMENTATION</h1>

The project involves developing a Tic-Tac-Toe game implementation incorporating the Alpha-Beta pruning with the Minimax algorithm. Using this algorithm, the computer player analyzes the game state, evaluates possible moves, and selects the optimal action based on the anticipated outcomes.

<h1>The Minimax algorithm</h1>

recursively evaluates all possible moves and their potential outcomes, creating a game tree.

<h1>Alpha-Beta pruning</h1>

Alpha–Beta (𝛼−𝛽) algorithm is actually an improved minimax using a heuristic. It stops evaluating a move when it makes sure that it’s worse than a previously examined move. Such moves need not to be evaluated further.

When added to a simple minimax algorithm, it gives the same output but cuts off certain branches that can’t possibly affect the final decision — dramatically improving the performance
<hr>

## PROGRAM/CODE:
```
# Alpha-Beta Pruning in Minimax Algorithm
# Tic-Tac-Toe Game

board = [" " for _ in range(9)]

HUMAN = "X"
AI = "O"

# Display the board
def display_board():
    print()
    for i in range(0, 9, 3):
        print(" | ".join(board[i:i+3]))
        if i < 6:
            print("--+---+--")
    print()

# Check winner
def check_winner():
    win_positions = [
        (0, 1, 2), (3, 4, 5), (6, 7, 8),
        (0, 3, 6), (1, 4, 7), (2, 5, 8),
        (0, 4, 8), (2, 4, 6)
    ]

    for a, b, c in win_positions:
        if board[a] == board[b] == board[c] != " ":
            return board[a]

    if " " not in board:
        return "Draw"

    return None

# Minimax with Alpha-Beta Pruning
def minimax(is_maximizing, alpha, beta):
    result = check_winner()

    if result == AI:
        return 1
    elif result == HUMAN:
        return -1
    elif result == "Draw":
        return 0

    if is_maximizing:
        best_score = -float("inf")

        for i in range(9):
            if board[i] == " ":
                board[i] = AI
                score = minimax(False, alpha, beta)
                board[i] = " "

                best_score = max(best_score, score)
                alpha = max(alpha, best_score)

                # Beta cutoff
                if beta <= alpha:
                    break

        return best_score

    else:
        best_score = float("inf")

        for i in range(9):
            if board[i] == " ":
                board[i] = HUMAN
                score = minimax(True, alpha, beta)
                board[i] = " "

                best_score = min(best_score, score)
                beta = min(beta, best_score)

                # Alpha cutoff
                if beta <= alpha:
                    break

        return best_score

# Find the best move for AI
def best_move():
    best_score = -float("inf")
    move = None
    alpha = -float("inf")
    beta = float("inf")

    for i in range(9):
        if board[i] == " ":
            board[i] = AI
            score = minimax(False, alpha, beta)
            board[i] = " "

            if score > best_score:
                best_score = score
                move = i

            alpha = max(alpha, best_score)

    return move

# Main game
def play_game():
    print("TIC-TAC-TOE USING ALPHA-BETA PRUNING")
    print("You are X | Computer is O")
    print("Positions are numbered from 1 to 9")

    while True:
        display_board()

        # Human turn
        try:
            move = int(input("Enter your move (1-9): ")) - 1

            if move < 0 or move > 8 or board[move] != " ":
                print("Invalid move! Try again.")
                continue

            board[move] = HUMAN

        except ValueError:
            print("Enter a valid number.")
            continue

        result = check_winner()

        if result:
            break

        # Computer turn
        print("Computer is thinking...")
        move = best_move()
        board[move] = AI

        result = check_winner()

        if result:
            break

    display_board()

    if result == "Draw":
        print("Game Draw!")
    elif result == HUMAN:
        print("You Win!")
    else:
        print("Computer Wins!")

# Start the game
play_game()

```
<h2>Sample Input and Output:</h2>

![image](https://github.com/natsaravanan/19AI405FUNDAMENTALSOFARTIFICIALINTELLIGENCE/assets/87870499/8d5e329a-9aff-41a6-bcf0-46efa10e1b92)
![image](https://github.com/natsaravanan/19AI405FUNDAMENTALSOFARTIFICIALINTELLIGENCE/assets/87870499/438b242d-54ba-443e-b040-a936e6ae3b55)
![image](https://github.com/natsaravanan/19AI405FUNDAMENTALSOFARTIFICIALINTELLIGENCE/assets/87870499/99a33390-fa11-4ade-a19f-e93bcd7aaec9)
![image](https://github.com/natsaravanan/19AI405FUNDAMENTALSOFARTIFICIALINTELLIGENCE/assets/87870499/440797bd-53cb-49c1-b18d-89776864c3e7)
![image](https://github.com/natsaravanan/19AI405FUNDAMENTALSOFARTIFICIALINTELLIGENCE/assets/87870499/81575a16-26b2-46f1-a8ac-27c9ed0a0fe5)

## OUTPUT:
<img width="235" height="722" alt="image" src="https://github.com/user-attachments/assets/6db47fa9-7e3a-470c-a185-cbb3b589449b" />

## RESULT:
          Thus the Implementation of Alpha-beta pruning of Minimax Search Algorithm for a Simple TIC-TAC-TOE game is executed successfully.
