The Great and Powerful Flarsheim
You’ll need to use many types of loops for this assignment.  Some may be nested in others, for instance you may have an outer loop in a game that keeps playing, and an inner loop performing another iterative task.  You’ll want to think and experiment with the best ways to implement.  In this lab, the great prognosticator “Flarsheim”, will let the user choose a number in their head from 1 to 100.  It will then ask the remainder of this number when divided by 3, 5 and 7.  Your program must validate proper input on each.  The remainder when divided by 3 can only be 0, 1 or 2.  The remainders for 5 and 7 are different.  To find what number the user is thinking of just find the number from 1 to 100 that has the same remainder for 3, 5, and 7 and astound them with the result.They are then asked if they want to play again.  The player may enter Y or N only.

First half of my code.
![screenshot 1](https://github.com/Ale-Fon/CS101L/blob/main/Assignment_3/screenshots/Screen%20Shot%202021-10-24%20at%202.50.02%20PM.png?raw=true)
In the screenshot above I made a variable and called it playing, then I set that to true. After that I made a while loop saying while playing is true to make the program start. Inside it I make another while loop and also make another variable setting that to true. so while the value is true, I put a if statement in it telling if the input is less than 0 to print out that statement and to repeat the code over until the user gives a number between 0 or 2.


Now this is the second half of my code shown below.
![ss 2](https://github.com/Ale-Fon/CS101L/blob/main/Assignment_3/screenshots/Screen%20Shot%202021-10-24%20at%202.50.20%20PM.png?raw=true)
In this one, I did the same thing as for asking what the remainder of three was, but changed it to 5 instead and changed up the numbers in the if statements so if the input is greater than 4 or less than 0 then it prints out those statements. Then I did the same thing for 7 but I once again changed up the numbers. I then take the input from each variable and then made a for loop of the number between 1, 100. I than took the variable from each input and took that remainder to maker sure that the number is the same as the one they guessed.

finally this is the last half of my code shown below.
![ss 3](https://github.com/Ale-Fon/CS101L/blob/main/Assignment_3/screenshots/Screen%20Shot%202021-10-24%20at%202.50.32%20PM.png?raw=true)
And finally I made a variable asking if they wanted to play again, and put if and elif statement for each condition such as if they put in Y or y then it will start the game over from the top. If they pressed N or n then it will stop the program completely.

That is how I solved this problem!

Here is the output of the code
![ss 4](https://github.com/Ale-Fon/CS101L/blob/main/Assignment_3/screenshots/Screen%20Shot%202021-10-24%20at%202.51.11%20PM.png?raw=true)