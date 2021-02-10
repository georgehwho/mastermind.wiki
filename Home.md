# Welcome to the mastermind wiki!

### Here is what I was thinking about when I wanted to build the game.

#### Structure:
* Game
  * Turn
    * Player
      * Pin
      * Ball

I figured going into this project since we are focusing on object oriented programming it would probably make sense to break the game up into all of its moving parts. So, what I did was visualize myself playing the game and noted what objects were needed for the game to work. 

- We have balls which can hold a color.
- We have pins which hold some binary logic which is correct and correct position.
- We have a player which has to interact with the objects and utilize them to play the game
- We have a turn class which is where the turn logic is stored and tells us whether a player wins or loses that round.
- We have a game class with takes in every turn and by piecing it all together creates a fully fleshed out game for us.

After I visualized these objects, I then thought about how I would want to code everything out.

### For Ball: 

Assumptions: Ball **has** to be able to hold a color

Code: 
- initiated with a color 
- that's... about it?

### For Pin:

Assumptions: Pin has to be able to tell us correct matches and whether those matches are in the correct position

Code:
- initiated with two different booleans
  - both `booleans` are set to `false` from the start
- there is a function that allows you to change the `booleans` from `false` to `true`
  - one function must be able to set the `pin variable` to `true` if only the color of the match is correct
  - one function must be able to set the `pin variable` to `true` if the position of the match is also correct

### For Player:

Assumptions: Player has to be able to manipulate the balls and pins

Code:
- initiated with the ability to store pins and balls
  - probably best to keep these empty from the start
- ability to generated random balls OR choose the hidden balls.
  - generate function needs to be able to generate 4 random balls out of 4 colors
    - intermediate option: 6 balls out of 5 colors
    - advanced option: 8 balls out of 6 colors
  - choosing the balls should allow you to set populate the balls given an input
- ability to check a guess against their set balls.
- ability to pick out the pins depending on a guess.
