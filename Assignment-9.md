Kansas City Police Crime Data
The Problem: This week you’ll read in a datafile containing crime information for 2019.  You will need to create the functions given below with the function signature given.  Function signature means the definition of the name of the function as well as any parameters and return values.  There will again be a unit test file to assist you.Each one will also show an example in the shell.  Once you write a function you can just hit F5 and then call the function from the shell to test it with different values.

This is how I solved this problem.

Here is the first screenshot.
![ss1](https://github.com/Ale-Fon/CS101L/blob/main/Assignment_9/screenshots/Screen%20Shot%202021-11-07%20at%209.57.29%20PM.png?raw=true)
Here I firstly imported CSV in order to read it. Then I made a variable and setting the months in it. After that I made a function that returns the month but if theres a higher number than 12 than it will print out that months has to be 1-12. Then I make a function that opens the file, reads it, then closes it as it returns it.

Here is the second screenshot.
![ss2](https://github.com/Ale-Fon/CS101L/blob/main/Assignment_9/screenshots/Screen%20Shot%202021-11-07%20at%209.57.40%20PM.png?raw=true)
In this function it fines the date in the file then strips it, afterwords it will get the date then, a variable with 0 but then add one too it. Afterwards it will return it. For the function below it, I did the same thing but added a split in it so whenever it returns it, it will be splited by a '/' then it will return it. lastly once again I did the exact same thing as the first function but with different variables.

Here is the third screenshot.
![ss3](https://github.com/Ale-Fon/CS101L/blob/main/Assignment_9/screenshots/Screen%20Shot%202021-11-07%20at%209.57.52%20PM.png?raw=true)
Here this function creates offense by its zip, which inside it has a for loop that grabs the offense from the file[7] which then strips it. Then it does the exact same thing for line[13] which is the zip code. Then I put a if statement which says if the offense is not in the zipcode, it will add it into the dict then return it after. Lastly to get the top 10 values or the max value of the file. I first set a variable then sorted the list items. Then I used lambda to make it reverse. Then I return top which the max value.

Here is the fourth screenshot.
![ss4](https://github.com/Ale-Fon/CS101L/blob/main/Assignment_9/screenshots/Screen%20Shot%202021-11-07%20at%209.58.03%20PM.png?raw=true)
Here will be the main function which everything goes. Here I set a variable making it true then make a while loop in it. Firstly trying a input which ask for the crime file. then it will put that into another variable then setting the invalid_file to false. However if the file is not one in the program then it will print out the statement shown.Below that it i set months which grabs one of our functions with list in it. Then I set top 10 months which thats another function with months inside of it. Which will then print out the highest offenses and month. I did the exact same thing as the one on top but changed it around to which is the highest function.

Here is the final screenshot.
![ss5](https://github.com/Ale-Fon/CS101L/blob/main/Assignment_9/screenshots/Screen%20Shot%202021-11-07%20at%209.58.10%20PM.png?raw=true)
Finally, here I call the zip code function and here I make another variable setting it to true and making a while loop with it. Here it will ask for an offense and if the offense is inside the zip then it will make the variable false, if its not in zip then it will print out that statement. After that It will then print out how the offenses in each zip code is from the input. That is how I solved this problem.

Here is the output of this program.
![ss6](https://github.com/Ale-Fon/CS101L/blob/main/Assignment_9/screenshots/Screen%20Shot%202021-11-07%20at%2010.00.21%20PM.png?raw=true)
![ss7](https://github.com/Ale-Fon/CS101L/blob/main/Assignment_9/screenshots/Screen%20Shot%202021-11-07%20at%2010.00.39%20PM.png?raw=true)

