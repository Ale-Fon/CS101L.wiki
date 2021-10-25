Check Digit
A check digit is a digit that is used in a string or value that determines if the rest of the value is correct.  A formula applied to the rest of the values is applied and the value is compared against the check digit, if they are equal, then the number was likely valid.  If they are not, then a character may have been entered incorrectly.Check digits are used in ISBN library book numbers, VIN numbers on your car, Credit Card Numbers and almost any place where data entry errors are likely to happen and must be avoided.

I will explain how I solved this problem.

This is my first screenshot.
![ss1](https://github.com/Ale-Fon/CS101L/blob/main/Assignment_5/screenshots/Screen%20Shot%202021-10-24%20at%209.35.32%20PM.png?raw=true)
Firstly I imported string since I will be using this. Then I made a function and setting a value in it and it converts for example 'A' into 0 and then returns it.

My second screenshot.
![ss2](https://github.com/Ale-Fon/CS101L/blob/main/Assignment_5/screenshots/Screen%20Shot%202021-10-24%20at%209.35.47%20PM.png?raw=true)
Secondly I make a variable calling it sum and equaling it to 0. Then I make a for loop and inside of it a make a if statement so for each variable in idnumber is a digit then it will multiply it by i in the range from 0 to 9 and add by 1. Else it would take the character value and do the same. Then it returns the sum modulus by 10

My third screenshot.
![ss3](https://github.com/Ale-Fon/CS101L/blob/main/Assignment_5/screenshots/Screen%20Shot%202021-10-24%20at%209.35.56%20PM.png?raw=true)
In this function I simply return true if the check digit is valid if it has no errors! and it returns false if it not and prints out why it's not valid. All of these are in their own if statements.

My fourth screenshot.
![ss4](https://github.com/Ale-Fon/CS101L/blob/main/Assignment_5/screenshots/Screen%20Shot%202021-10-24%20at%209.36.08%20PM.png?raw=true)
In this screenshot it returns the school the 5th index or 6th is for. So i made a list of the school and so we took the 5th variable in idnumber and subtract it by 1 so it can determine what school it is. The function in the bottom does the same but instead returns what grade level you are in.

My fifth screenshot.
![ss5](https://github.com/Ale-Fon/CS101L/blob/main/Assignment_5/screenshots/Screen%20Shot%202021-10-24%20at%209.36.15%20PM.png?raw=true)
This screenshot shows the main function of my code, we add each and single function into it. Inside of it is a while loop that ask you to enter your library card and if you hit the enter ket it will stop the program. Then if the idnumber is true then it tells you its valid and gives what school you are in and what grade you are. Then if its not valid then it will tell you it is not.

Here is the final screenshot of how it worked out.
https://github.com/Ale-Fon/CS101L/blob/main/Assignment_5/screenshots/Screen%20Shot%202021-10-24%20at%209.41.16%20PM.png?raw=true

