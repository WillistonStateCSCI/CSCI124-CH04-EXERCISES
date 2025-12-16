# CSCI124-CH04-EXERCISES
Programming Exercises From C++ Programming: From Problem Analysis to Program Design by DS Malik
## CH04PE02 Instructions  
Write a program that prompts the user to input three numbers. 
The program should then output the numbers in ascending order, separated by a single space.
### CH04PE02 Test  
**Input**  3 1 2  
**Output** 1 2 3  
## CH04PE04 Instructions
The statements in the file *CH04PE04.cpp* are in an incorrect order. 
 
Rearrange the statements so that they prompt the user to input:
* The shape type (rectangle, circle, or cylinder) 
* The appropriate dimension of the shape.

> Note: For grading purposes place the cylinder height statement before the radius statement.

The program then outputs the following information about the shape: 
* For a rectangle, it outputs the area and perimeter 
* For a circle, it outputs the area and circumference
* For a cylinder, it outputs the volume and surface area.

> Use **3.1416** as the constant value for any calculations that may need $pi$.

After rearranging the statements, your program should be properly indented.
### CH04PE04 Test 1  
**Input**  
rectangle  
3  
5   
**Output**  
Area of the rectangle = 15.00  
Perimeter of the rectangle = 16.00  
### CH04PE04 Test 2  
**Input**  
circle  
4   
**Output**  
Area of the circle = 50.27  
Circumference of the circle: 25.13  
### CH04PE04 Test 3  
**Input**  
cylinder  
3  
1     
**Output**  
Volume of the cylinder = 9.42  
Surface area of the cylinder: 25.13  
## CH04PE06 Instructions  
A box of cookies can hold **24** cookies, and a container can hold **75** boxes of cookies. 

Write a program that prompts the user to enter:
* The total number of cookies.

The program then outputs:
* The number of boxes and the number of containers to ship the cookies. 

Note that each box must contain the specified number of cookies, and each container must contain the specified number of boxes. If the last box of cookies contains less than the number of specified cookies, you can discard it and output the number of leftover cookies. 

Similarly, if the last container contains less than the number of specified boxes, you can discard it and output the number of leftover boxes.
### CH04PE06 Test 1  
**Input**  
5000  
**Output**  
The number of cookie boxes needed to hold the cookies: 208  
Leftover cookies: 8  
The number of containers needed to store the cookie boxes: 2  
Leftover boxes: 58  
### CH04PE06 Test 2  
**Input**  
5400  
**Output**  
The number of cookie boxes needed to hold the cookies: 225  
The number of containers needed to store the cookie boxes: 3  
## CH04PE12 Instructions  
Write a program that implements the algorithm that you designed in *Exercise 34* of this chapter (*Chapter 4*). The instructions to *Exercise 34* have been posted below for your convenience.  

**Chapter 4 - Exercise 34**  
Suppose that `billingAmount` is a `double` variable, which denotes the amount you need to pay to the department store. If you pay the full amount, you get **$10.00** or **1%** of the `billingAmount`, whichever is smaller, as a credit on your next bill; If you pay at least **50%** of the `billingAmount`, the penalty is **5%** of the balance; If you pay at least **20%** of the `billingAmount` and less than **50%** of the `billingAmount`, the penalty is **10%** of the balance; otherwise the penalty is **20%** of the balance. Design an algorithm that prompts the user to enter the billing amount and the desired payment. The algorithm then calculates and outputs the credit or the remaining balance. If the amount is not paid in full, the algorithm should also output the penalty amount.

Examples of the program are shown below:  
```
Enter the billing amount: 100000

Enter the payment amount: 18000

The penalty added to the next bill is: $16400.00
The unpaid balance including the penalty is: $98400
```
```
Enter the billing amount: 10000

Enter the payment amount: 10000

Thank you for paying the full amount.
You will receive $10.00 credit on your next bill.
```

> Since your program handles currency, make sure to use a data type that can store decimals with a precision to 2 decimals.
### CH04PE12 Test 1  
**Input**  
100000  
18000  
**Output**  
The penalty added to the next bill is: $16400.00  
The unpaid balance including the penalty is: $98400.00  
### CH04PE12 Test 2    
**Input**  
10000  
10000  
**Output**  
Thank you for paying the full amount.  
You will receive $10.00 credit on your next bill.  
