Fuel Economy

In this lab we’ll write a program to read through a file containing information about fuel economy and output the results to a file above a threshold that the user gives.  If the user wants to see all vehicles with a combined mpg greater than 50, then your program will output that information to the file of their choosing.  The information is tab-delimited.  When you read a line from the file, the values are separated by the tab character \t.  There are many ways to split this string data.

This is how I solved the program.

first half of my code.
![ss1](https://github.com/Ale-Fon/CS101L/blob/main/Assignment_7/screenshots/Screen%20Shot%202021-10-24%20at%2010.32.37%20PM.png?raw=true)
For these functions. I made a while true loop, and then I tried to make the user input file. then i would open that file up and then return it. expect if the file could not be found and if there was a IO error then it prints out the file name. Then the second input its just the same as the second one but has not filenotfound error.

Second half of my code.
![ss2](https://github.com/Ale-Fon/CS101L/blob/main/Assignment_7/screenshots/Screen%20Shot%202021-10-24%20at%2010.32.47%20PM.png?raw=true)
Then for this function I made a while loop as its true. then I try the user to ask them what the minimum mpg is. Then i write some if statements, so if its less than or equal to 0 it will print out that statement and tries again. Then for the elif if the input is greater than 100, then it will print out that statement and it will try again. Otherwise it will return the mpg if it's a good number. But if the user types something that is not a value then it will print out a statement and tries again. Then it would ask the user to input the vehicle file. it would read it out.

final part of my code.
![ss3](https://github.com/Ale-Fon/CS101L/blob/main/Assignment_7/screenshots/Screen%20Shot%202021-10-24%20at%2010.32.54%20PM.png?raw=true)
I then ask the user to input the file they want it to be outputted to, then make a for loop for each line inside the vehicles files, except if there was a error inside one of those cars. Then it will print it out and pass it.

here is the part of the program asking for the inputs.
![ss4](https://github.com/Ale-Fon/CS101L/blob/main/Assignment_7/screenshots/Screen%20Shot%202021-10-24%20at%2010.33.33%20PM.png?raw=true)

then this is the output of the screenshot on top of this one.
![ss5](https://github.com/Ale-Fon/CS101L/blob/main/Assignment_7/screenshots/Screen%20Shot%202021-10-24%20at%2010.33.44%20PM.png?raw=true)
There was much more things that was printed out in this but I couldn't include it in one screenshot.