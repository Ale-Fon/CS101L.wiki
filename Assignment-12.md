Turtle

Problem:  We’re going to use the turtle module to draw on the screen a little.

This is how I did it.

This is first half of my code.
![ss1](https://github.com/Ale-Fon/CS101L/blob/main/Assignment_12/screenshots/Screen%20Shot%202021-12-06%20at%2011.56.43%20PM.png?raw=true)
Firstly, I imported turtle and made a class called point giving the argument of object. Inside I made an method called init with self, x, y, and color as its argument. Then I set the variables in it. Afterwards I make another method which draws the dot using the x,y and color and makes a little pad or paper which can be used to draw it. Then I make another function which actually draws it. Next I make a class calling it Box which inherits the methods in the class Point. Which Then I set the arguments inside the Init then make a super init which x1,y1, and color has it arguments. Then setting width, height to a self variable.

Here is the second half of my code.
![ss2](https://github.com/Ale-Fon/CS101L/blob/main/Assignment_12/screenshots/Screen%20Shot%202021-12-06%20at%2011.56.50%20PM.png?raw=true)
Now I made a function calling it the draw action, having self as an argument. From there I make a for loop to turn in range of 2. Then I use turtle to go forward the width then right 90. then forward of the height. Here I make another class calling it box filled which inherits the box class, then I make a function called init, and giving it a self, x1, y1, width, height, color, and fill color argument. Then I make a super Init that takes each one of them except the fill color. I make the fill color its own self variable. Then I make a draw function which has the self in it. Then for the box to be filled I make turtle.color and inside of it I put self.color, and self.fillcolor. Then I begin the fill then the draw action after it I end the fill. After that I make another function called Circle which inherits the point class. Which almost does the same as the box but instead it has radius which I have to give it self variable. Then I have to make another draw action that uses the radius. From there I make another class called Circle Filled which will fill the circle. It will inherit the Circle class then I make an init function but uses fill color at the end. Then I make a super init that takes everything but the fill color. I make the fill color into a self variable, Then I do a draw function will does the same as the box filled function.

Here is the last half of my code.
![ss3](https://github.com/Ale-Fon/CS101L/blob/main/Assignment_12/screenshots/Screen%20Shot%202021-12-06%20at%2011.56.58%20PM.png?raw=true)
Here are the points that I used for the program to make the circles and boxes.

Here how the output ended.
![ss4](https://github.com/Ale-Fon/CS101L/blob/main/Assignment_12/screenshots/Screen%20Shot%202021-12-06%20at%2011.57.04%20PM.png?raw=true)

That's how I solved this program.

