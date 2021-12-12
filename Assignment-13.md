Unit Testing

Problem: Automated testing is an important skill for developers.  You can easily run a multitude of tests to make sure your functions and classes work as intended.  As you add functionality it will give you the peace of mind to know you haven’t broken anything.

This is how I solved this problem.

This is the grades program.
![ss1](https://github.com/Ale-Fon/CS101L/blob/main/Assignment_13/screenshots/Screen%20Shot%202021-12-12%20at%204.39.02%20PM.png?raw=true)
This is where we will find the total, average and median of the main program. For each function we past the values in the list and turn it into floats. For the first function, we set total = 0 which for every item in values, it will add the total with item then equal to a new one. It will then return the total. For average if the length of values equals 0 then it will return that the number is not a number. If it does not equal zero than it will return the total values divided by the length values. As for the median it will try to sort the values in the list, then it will take the length the values // by 2. Then I make a if statement saying if the length of values divisor of 2 does not equal 0 than it will return data index, otherwise it will take data index subtracted by 1 than add data index divided by 2. Then I make a except saying if the length of values = 0 then it will raise a Value Error.

Here is the main program.
![ss2](https://github.com/Ale-Fon/CS101L/blob/main/Assignment_13/screenshots/Screen%20Shot%202021-12-12%20at%204.39.17%20PM.png?raw=true)
Here in my main program, here I import unit test, math, and our program of grades. I firstly made a class called grade test which takes the argument of unit test.Testcase. I then made a function called test_total_returns_total_of_list with the argument of self. Here I made a variable called result equaled to grades.total with the list of 1, 10, and 22. Then I make a self statement called assertequal which gives the result and 33. For the next function its like the same as the top one but it has no values in the list which the grade program will make it 0. Onto the next function this time will be the average which will have the variable result, which will have a list in it. Below it I made another self which almost equals 5.3333. It would be the same to the average function below it too. For the function returns_nan which will return 0 since it the list has no variable. Now i made a function with the median, which will sort the list and grab the one in the middle. The result would be 2 in that function. For the second function it will sort it again, then find the median in the list but since theres a even amount of variables in the list it will find a point in between them, in which case its 2.5. Below that function is one which raises a value error when the list is empty.

Here is how the program went.
![ss3](https://github.com/Ale-Fon/CS101L/blob/main/Assignment_13/screenshots/Screen%20Shot%202021-12-12%20at%204.39.35%20PM.png?raw=true)


That is how I solved this program.