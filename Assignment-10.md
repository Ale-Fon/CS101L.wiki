Word Count

The problem: Was to create a program which counts the words in a file and outputs the top 10 of it.

Here is how I solved this program.

Here is the first screenshot.
![ss1](https://github.com/Ale-Fon/CS101L/blob/main/Assignment_10/screenshots/Screen%20Shot%202021-11-14%20at%2011.33.02%20PM.png?raw=true)
Sorry I may go out of order, but I firstly made a function which opens up the file, first it ask the user for it to input a file name. Which if they input a incorrect one, then it will print out a statement and makes them do it over. However, when reading the correct file. It will read it, then I made a variable calling it change, which has every punctuation in the file taken away with the for loop below it. After that it will split it up into groups then return it. Afterwards above that function is how we will get the word count, if the word has more than 3 letters than it will add a count to it and each time its seen in the file then it will add another to that count, then it will return it.

Here is the second screenshot.
![ss2](https://github.com/Ale-Fon/CS101L/blob/main/Assignment_10/screenshots/Screen%20Shot%202021-11-14%20at%2011.33.48%20PM.png?raw=true)
From here we get the top 10 of the files of which is shown the most in the file. After that it's the main function. Which here we a variable called word_list which grabs our function open file. After that words will be set to have get_words and inside of it word_list. After that we make a variable that will give us the top 10 words. Then we format how the output gonna look which will have the top 10 words mostly used. Then below all of that it will show how many words have occur once.. then how many unique words are in the document.

Here is the output of the program.
![ss3](https://github.com/Ale-Fon/CS101L/blob/main/Assignment_10/screenshots/Screen%20Shot%202021-11-14%20at%2011.35.08%20PM.png?raw=true)