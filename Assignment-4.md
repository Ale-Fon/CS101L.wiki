Slots
In this program you are going to simulate a slot machine in Pierson Hall.  The slot machine has 3 reels and each reel will have numbers ranging from 1 to 10.  The user can choose how many chips they start out with.  They are allowed to wager between 1 to the amount of bank they currently have on each spin.  If they match 3 numbers, they will win 10 times their wager.  If they match 2 numbers they will win 3 times their wager.

This is how I solved this problem and sorry it may be out of order.

In this screen shot below.
![ss 1](https://github.com/Ale-Fon/CS101L/blob/main/Assignment_4/screenshots/Screen%20Shot%202021-10-24%20at%204.28.07%20PM.png?raw=true)
I firstly Asks the user if they want to play again, it returns False if N or NO, and True if Y or YES.  however it Keeps asking until they respond yes. Then I asks the user for a wager chip amount. The program continues to ask if they result is <= 0 or greater than the amount they have.

Now in this screenshot below.
![ss 2](https://github.com/Ale-Fon/CS101L/blob/main/Assignment_4/screenshots/Screen%20Shot%202021-10-24%20at%204.28.16%20PM.png?raw=true)
I had to import random in it and then make three variables with the range from 1 to 10. Then it returns then reels. Secondly I make a variable called match and set that to 0. After I make f statements saying if these reels match with another one then it returns 3 for all 3 match, 2 for 2 alike and 0 for none alike. Inside of the if statements, each adds and equals into the match variable.

In this screenshot shown below.
![ss 3](https://github.com/Ale-Fon/CS101L/blob/main/Assignment_4/screenshots/Screen%20Shot%202021-10-24%20at%204.28.37%20PM.png?raw=true)
I ask the user how much chips they wanna start off with. it loops until the value is greater than 0 and less than 101. I write if statements stating if the value is greater than or equal to 101 and less than or equal to 0. Below that there is another function that returns how much the payout is. I made a variable and set that to 0. then I write if statements saying if matches = 3 than the payout will multiply the wager by 10, the same with if there was 2 matches but it multiples by 3, then if none match it multiples by -1. finally it returns.

here shows the main function of the code where we put in our functions.
![ss 4/5](https://github.com/Ale-Fon/CS101L/blob/main/Assignment_4/screenshots/Screen%20Shot%202021-10-24%20at%204.28.44%20PM.png?raw=true)
here playing is set to true then made a while loop. inside of that I made another one stating if bank is greater than 0 then to keep the program running.

this is just the final piece of the other screen shot.
![ss 6](https://github.com/Ale-Fon/CS101L/blob/main/Assignment_4/screenshots/Screen%20Shot%202021-10-24%20at%204.28.51%20PM.png?raw=true)

Here is the results!
https://github.com/Ale-Fon/CS101L/blob/main/Assignment_4/screenshots/Screen%20Shot%202021-10-24%20at%204.27.52%20PM.png?raw=true