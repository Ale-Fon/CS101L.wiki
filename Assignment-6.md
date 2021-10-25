Caesar Cipher

The Caesar Cipher is an encryption/decryption method that shifts the alphabet.  For instance, if you have a cipher that shifts by 1, A would become B, B would become C, Z would wrap and become A.  To decrypt that cipher you simply shift by -1.  It is a very simple cipher that is easily broken.

We need you to write a utility that Encodes and Decodes a Cipher. 

This is how I solved this problem.

firstly here is the first half of my code.
![ss1](https://github.com/Ale-Fon/CS101L/blob/main/Assignment_6/screenshots/Screen%20Shot%202021-10-24%20at%2010.14.50%20PM.png?raw=true)
For my first function I would set a variable in it and put a empty string in it. After that I made a for loop in range of 0 to the length of string_text. Then write a if statement saying each character in string_text equals 32. encrypted will be added and equal to character of 32. Else the values in string_text adds with the int_key. Then it returns the encrypted value but in upper case letters. For the second function it is the same as the top one but for the else statement we subtract the int_key instead of adding it.

secondly this is the second half of my code.
![ss2](https://github.com/Ale-Fon/CS101L/blob/main/Assignment_6/screenshots/Screen%20Shot%202021-10-24%20at%2010.10.31%20PM.png?raw=true)
Secondly, I made another function called get_input. In it A set a variable and set that to true and while its true, I ask the user for a input. then wrote a if and elif statement stating that if ask = 1 then it returns a string '1' and it does the same with the other elif statement up to 'Q' which ends the program. The else statement states if they type anything else then 1, 2, or Q then it will ask the user to try again and it will ask them to input their selection again. The function under that isn't anything that big but the menu. So I printed out each one.

This is the last/main of my code.
![ss3](https://github.com/Ale-Fon/CS101L/blob/main/Assignment_6/screenshots/Screen%20Shot%202021-10-24%20at%2010.10.40%20PM.png?raw=true)
here is the main statement of my code. inside of it it has a variable that is set to true. inside of it is if and elif statements. inside of them has some functions in them which were already explained. then the else is for when they entered 'Q' in the choice section and it will print that out and set again to false and end the program.

This is how the code went.
![ss 4](https://github.com/Ale-Fon/CS101L/blob/main/Assignment_6/screenshots/Screen%20Shot%202021-10-24%20at%2010.11.56%20PM.png?raw=true)
