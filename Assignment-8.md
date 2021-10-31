Weighted Grades

Problem: We’re going to work on something that is important to all students, grade weighting.  Our program will allow the user to enter 2 types of grades; Tests and Programs.  Each of our scores is assumed to be out of 100, so we only need the users score.  The tests are 60% of a student’s grade, while the assignments are 40%.  In order to calculate the final score, we multiply the mean score of the tests by 0.6 and add it to the mean of assignments multiplied by 0.4.

I will explain on how I solved this problem.

below is the first screenshot
![ss1](https://github.com/Ale-Fon/CS101L/blob/main/Assignment_8/screenshots/Screen%20Shot%202021-10-31%20at%201.02.05%20AM.png?raw=true)
Here its nothing special, I had to import both math and mean to get my results. But here is the print menu which will guide us from where we are gonna go on this program.

Here is the second screenshot.
![ss2](https://github.com/Ale-Fon/CS101L/blob/main/Assignment_8/screenshots/Screen%20Shot%202021-10-31%20at%201.02.11%20AM.png?raw=true)
Now here this is where we get our input from the user. I made a variable and set that to true and made a while loop with it. There I ask the user to input either 1,2,3,4,5,6,D, Or Q. Which then will return that. If they enter anything else than those than the code will repeat itself until they enter a valid one.

Here is the Third screenshot.
![ss3](https://github.com/Ale-Fon/CS101L/blob/main/Assignment_8/screenshots/Screen%20Shot%202021-10-31%20at%201.02.20%20AM.png?raw=true)
Here I have three functions. The first one, I called it and put scores inside of it. Then I set a variable to true and made a while loop. Then I make the user input a test score from 0 to 100. if its less than 0 then it will print out that statement. else it makes the variable false then appends it to a list called score. For the second function I did the same while loop as the top one but this time i put a if statement outside the while loop stating if the input the user put is inside the list scores. Then it will remove it from the list, otherwise it will print out that it couldn't find it. For the last one its just clearing out the list if they input 3.

Here is the fourth screenshot.
![ss4](https://github.com/Ale-Fon/CS101L/blob/main/Assignment_8/screenshots/Screen%20Shot%202021-10-31%20at%201.02.28%20AM.png?raw=true)
This is the just the same thing as the explanations on top. I just changed the names around and function names.

Here is the fifth screenshot.
![ss5](https://github.com/Ale-Fon/CS101L/blob/main/Assignment_8/screenshots/Screen%20Shot%202021-10-31%20at%201.02.36%20AM.png?raw=true)
Here we had to get the std score from all the values. So what I did was set a variable and put a mean with from the list scores. From there I make a variable and set it to 0. Then I make a for loop stating any variable in scores will be added into num after its subtracted by its mean then to the power of two. After I make another function which gets num divided by scores but square rooted. After all of that its returned.

Here is the sixth screenshot.
![ss6](https://github.com/Ale-Fon/CS101L/blob/main/Assignment_8/screenshots/Screen%20Shot%202021-10-31%20at%201.02.46%20AM.png?raw=true)
Here is the display function which displays what the score is. here I print out the layout of how it will look. Then I put a if statement stating, if test count equals 0 then it will print out N/A unless theres a score there. Then it's the same from the assignment part. Then below it, I have if and elif statements for the weighted score. Lastly, it also displays how much test or assignments we added into it.

Here is the seventh and eighth screenshot.
![ss7](https://github.com/Ale-Fon/CS101L/blob/main/Assignment_8/screenshots/Screen%20Shot%202021-10-31%20at%201.03.03%20AM.png?raw=true)
![ss8](https://github.com/Ale-Fon/CS101L/blob/main/Assignment_8/screenshots/Screen%20Shot%202021-10-31%20at%201.03.10%20AM.png?raw=true)
Oh there it is! the rest of the weighted part. Anyways after that its the main function which just displays everything. However this is where how many test or assignments we added come in handy. For adding it adds one test or assignment to the count. For removing, it removes the certain assignment or test score and removes 1 from the count. Then clear which clears the list. So it deletes everything in it. Then one displays the scores then the last one which quits the program.

here is how the program works out!
![ss9](https://github.com/Ale-Fon/CS101L/blob/main/Assignment_8/screenshots/Screen%20Shot%202021-10-31%20at%201.00.37%20AM.png?raw=true)
![ss10](https://github.com/Ale-Fon/CS101L/blob/main/Assignment_8/screenshots/Screen%20Shot%202021-10-31%20at%201.00.59%20AM.png?raw=true)
![ss11](https://github.com/Ale-Fon/CS101L/blob/main/Assignment_8/screenshots/Screen%20Shot%202021-10-31%20at%201.01.20%20AM.png?raw=true)
![ss12](https://github.com/Ale-Fon/CS101L/blob/main/Assignment_8/screenshots/Screen%20Shot%202021-10-31%20at%201.01.40%20AM.png?raw=true)
![ss13](https://github.com/Ale-Fon/CS101L/blob/main/Assignment_8/screenshots/Screen%20Shot%202021-10-31%20at%201.01.50%20AM.png?raw=true)

This is how I solved this program!