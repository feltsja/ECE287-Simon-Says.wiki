As discussed in the README within the project, the game design was broken into two main components: getting the Simon Says game to work, and then adding in the VGA display. To get started, let's go over the basics of the initial game design at a first glance. The game works in a series of rounds, where each round adds on to the previous round by adding another color/number to a sequence that gets repeated each round, and then after the round's sequence is shown the user then gets to reply with what they believe the sequence was. So what's the best way to go about this?

# The Sequence

To generate the sequence of colors/numbers that will be used throughout the game, I decided to use a random number generator module that will create a 128 bit number, but will just give the main program 20 bits to work with. The reason for 20 bits is because we are going to use 10 rounds within the game and each round will display 1 out of 4 colors/numbers. To generate 4 different combinations, that would require 2 bits for each new addition to the sequence each round, so 10 rounds * 2 bits each = 20 randomized bits needed. 

This sequence of 20 bits begins to generate once the user has flipped the 'start' switch (SW[16]), and becomes a saved value once the 'initialize' switch is flipped (SW[13]).  Within the simon_says.v, these are the START and INIT states from the parameter. 

# The Rounds

Now that the randomized sequence has been generated, the game will then go through its rounds until the user completes 10 rounds or fails to guess correctly. To begin each round, the user will have to press KEY[3] to say "I am ready to begin the round," otherwise each round will begin immediately after the last and the display/guessing will bleed into one another. Once the round begins, the game internally sets a counter to see how far within the sequence it needs to go. So if it is round 2, then it will iterate two times, once to show the display from round 1 and then a second time to show the new addition to the sequence. This counter will increase continuously until it reaches the round number, which will then shift the game to the guessing stage. 

When it is time to guess, a second counter begins to do the same as the previous one. This second counter is so the program knows which 2 bits in the sequence the user is guessing for, and the counter will increment until the user has either guessed for each sequence or has guessed incorrectly. Because the user has the chance to have to flip multiple switches when making their guess (SW[2:0]), once the user is ready to give an answer they will press KEY[0]. If their guess is incorrect, then the game will go to the RESET state and the done LED will turn on (furthest left RED LED). If the guess is correct, then they can continue guessing if there is more bits within the sequence to guess. Once they have correctly guessed through the current sequence, then the rounds will increment by one and the next round can be begun by pressing KEY[3] again.

# Game Over

Once the user has completed either all 10 rounds or guessed incorrectly on one of the rounds, the game will go to the RESET state. Within the RESET, once the 'start', 'initialize', and 'rst' switches (SW[16], SW[13], SW[17]) are all switched low the game will reset and can be played through again.

# VGA Incorporation 

