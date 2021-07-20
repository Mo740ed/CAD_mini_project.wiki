Welcome to the CAD_mini_project wiki!

Tic Tac Toe is a very popular paper-and-pencil game in a 3x3 grid for two players. The player who makes the first three of their marks in a diagonal, vertical, or horizontal row wins the game.
Here, I design, implement and simulate the Tic Tac Toe game in Verilog using Quartus ii.

Firstly, the Tic Tac Toe game is designed and implemented in Quartus ii. However, let's define the rules for the game at first. In this game, a player plays the Tic Tac Toe game with a computer. When the player/ computer plays the game, a 2-bit value is stored into one of the nine positions in the 3x3 grid like Xs/ Os in the real paper-and-pencil version. 2'b00 is stored into a position when neither the player nor computer played in that position. Similarly, 2'b01 (X) is the value to be stored when the player played in the position, and 2'b10 (O) is the value to be saved when the computer played in the position. The player/ computer plays the game by pressing the corresponding button. Red/ Green LED is lit in a position when the position is played by the player/ computer respectively.

The player/ computer wins the game when successfully placing three similar (01-Xs) or (10-Os) values in the following row pairs: (1,2,3); (4,5,6);(7,8,9); (1,4,7); (2,5,8);(3,6,9); (1,5,9);(3,5,7).

The winner detecting circuit is designed to find the winner when the above winning rule is matched. To detect an illegal move, a comparator is needed to check if the current position was already played by either the computer or player. Moreover, “No space” detector is to check if all the positions are played and no winner is found.

1. IDLE(00): when waiting for the player/ computer to play or when resetting the circuit, the FSM is at the IDLE state.

2. PLAYER(01): The player turns to play and “01” to be stored into the decoded position.

3. COMPUTER(10): 
The computer turns to play and “01” to be stored into the decoded position.

4. Game_over(11): The game is finished when there is a winner or no more space to play.

Inputs of the controller of the Tic Tac Toe game:

a. Reset :

Reset = 1: Reset the game when in the Game_Over state.

Reset = 0: The game begins.

b. Play: 

Play = 1: When in the IDLE state, play = 1 is to switch the controller to the PLAYER state and the player plays.

Play =0: Stay in the IDLE state.

c. PC 

PC = 1: When in COMPUTER state, PC = 1 is to switch to the IDLE state and the computer plays. 

PC =0 : stay in COMPUTER state.

d. Illegal_move 

Illegal_move = 0: When in PLAYER state, Illegal_move = 0 is to switch to COMPUTER state and let computer plays when PC = 1.

Illegal_move = 1: Illegal moving from the player/ computer and switch to the IDLE state.
e. No_space 
No_space = 0: still have space to play, continue the game.
No_space = 1: no more space to play, game over, and need to reset the game before playing again.
f. Win
Win = 0: Still waiting for the winner
Win = 1: There is a winner, finish the game, and need to reset the game before playing again.

Let's start in a step-by-step tutorial in quartus ii.


<img width="630" alt="1" src="https://user-images.githubusercontent.com/87338246/126339615-73f0f833-1534-41c4-963b-be7ce97d7c2a.PNG">

<img width="553" alt="2" src="https://user-images.githubusercontent.com/87338246/126340051-19ef9cc9-740c-471a-999b-8df4df75b40c.PNG">
<img width="550" alt="3" src="https://user-images.githubusercontent.com/87338246/126340069-11a5a0f3-2023-4afb-88bb-c7aa07867cf8.PNG">
<img width="368" alt="4" src="https://user-images.githubusercontent.com/87338246/126340093-6cee164b-f81c-4f04-bebc-5f870a0c70a3.PNG">
<img width="569" alt="5" src="https://user-images.githubusercontent.com/87338246/126340113-ad4dc546-af55-47b5-b76a-e1fef5de55b7.PNG">
<img width="420" alt="6" src="https://user-images.githubusercontent.com/87338246/126340134-3ee79c21-c4a1-4abe-b810-e75608b2eafe.PNG">
<img width="363" alt="7" src="https://user-images.githubusercontent.com/87338246/126340141-87bfee7d-33a8-4cfb-890b-9dd546e97c7f.PNG">
<img width="386" alt="8" src="https://user-images.githubusercontent.com/87338246/126340156-1ba69266-1ab9-429a-a8b6-ce0b27a0ac0b.PNG">
<img width="190" alt="9" src="https://user-images.githubusercontent.com/87338246/126340175-400c810f-98c0-4b8b-a699-b7a7761b044a.PNG">
<img width="337" alt="10" src="https://user-images.githubusercontent.com/87338246/126340184-cd54c023-7479-4e1b-91dc-71dfdceba26c.PNG">
<img width="337" alt="10" src="https://user-images.githubusercontent.com/87338246/126340199-9583f2ab-d9c4-4774-b7dd-549c21158a4d.PNG">
<img width="960" alt="12" src="https://user-images.githubusercontent.com/87338246/126340232-2a87bf66-d637-4e24-a4ba-02c18605b479.PNG">
<img width="325" alt="13" src="https://user-images.githubusercontent.com/87338246/126340325-ba8ddbdf-7e7d-4de5-bc3d-e434c417fa44.PNG">
<img width="960" alt="14" src="https://user-images.githubusercontent.com/87338246/126340368-42c50292-35de-482b-9266-957a44e42a87.PNG">
<img width="404" alt="15" src="https://user-images.githubusercontent.com/87338246/126340423-193ac0cf-f5bb-4ce9-b828-40915b651bc1.PNG">
<img width="632" alt="16" src="https://user-images.githubusercontent.com/87338246/126340476-0d631a3f-0ee9-4938-b274-7011166343cf.PNG">
<img width="512" alt="17" src="https://user-images.githubusercontent.com/87338246/126340501-3ebc2f64-d5f1-4aa1-93b5-253b9b5c070b.PNG">
<img width="430" alt="18" src="https://user-images.githubusercontent.com/87338246/126340528-6701a536-c48e-4e14-9977-ab5799cea8c1.PNG">
<img width="380" alt="19" src="https://user-images.githubusercontent.com/87338246/126340549-19ce7962-77ec-466f-a7b4-d94c5bf8dbe8.PNG">
<img width="55" alt="20" src="https://user-images.githubusercontent.com/87338246/126340573-38b01c88-571c-40e3-b758-6565ba5d4208.PNG">
<img width="344" alt="21" src="https://user-images.githubusercontent.com/87338246/126340594-cc909092-ec51-408a-ae0f-3a762fd5a53e.PNG">
<img width="348" alt="22" src="https://user-images.githubusercontent.com/87338246/126340629-8874b3f7-376c-4816-9154-f949404d21c4.PNG">
<img width="513" alt="23" src="https://user-images.githubusercontent.com/87338246/126340667-d0b6ce5b-d7ac-445a-9c96-28f5bdf98a35.PNG">



