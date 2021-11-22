Clock

problem:
We’ll use our skills to create a clock class that can keep track of hours, minutes and seconds. The you should be able to create an instance with values for hour, minutes and seconds.

This is how I solved this problem.

This is the first screenshot of my code.
![ss1](https://github.com/Ale-Fon/CS101L/blob/main/Assignment_11/screenshots/Screen%20Shot%202021-11-21%20at%207.37.24%20PM.png?raw=true)
Here I firstly, imported time, then I made our class calling it clock setting it as an object. Then I make a function calling it __init__ putting in self, hours, minutes, and seconds as the arguments. Then I put self hour, minute, and second. Then I make a new function which returns hours as setter, then make another function as the getter that makes self.hour equal the input of hours then the divisor by 24. Then I do the exact same thing for minute and second.

Second half of my code.
![ss2](https://github.com/Ale-Fon/CS101L/blob/main/Assignment_11/screenshots/Screen%20Shot%202021-11-21%20at%207.38.27%20PM.png?raw=true)
Here I make a function calling it time with the argument self. Here I turn every self.hour, minute, and second. Then I make a getter function which makes it equal to a variable. I then make a function called tick. Here I get self.second which equals to it self but added by one. Now I make a if statement saying if self.second is greater than or equal to 60, then seconds will equal 0 and minute will add 1. then if minute equals or is greater than 60. then it will equal 0 and add 1 to hour. Lastly, if hour is greater than or equal to 24. it will make hour equal 0. Lastly, I make a function the __str__ function which will make the am or pm. Then I will return the format of how I want the clock to look like.

Last piece of my code.
![ss3](https://github.com/Ale-Fon/CS101L/blob/main/Assignment_11/screenshots/Screen%20Shot%202021-11-21%20at%207.38.41%20PM.png?raw=true)
Here is the main function which will ask the user to input the current hour, minute, and second. Then I set a variable called clock which takes the class and inputs. Then I make a while loop, and while it's true, it will continue to print out the clock.

This is how the output is.
![ss4](https://github.com/Ale-Fon/CS101L/blob/main/Assignment_11/screenshots/Screen%20Shot%202021-11-21%20at%207.36.20%20PM.png?raw=true)

This is how I solved this problem.