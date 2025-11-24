# Java_Asg-3
Student Result Management System

This is a simple Java console project that stores student details, validates marks, calculates the average, and shows the final result (Pass/Fail). The project also demonstrates basic exception handling concepts.

Files Included

Student.java

Stores roll number, name, and 3 subject marks.

Validates marks using a custom exception.

Calculates average and displays result.

InvalidMarksException.java

A custom exception class.

Thrown when marks are less than 0 or greater than 100.

ResultManager.java

Contains the main menu (Add Student, Show Details, Exit).

Manages input using Scanner.

Uses try–catch blocks to handle invalid input, null values, invalid marks, etc.

Features

Add multiple students.

Validate marks using a custom exception.

Display student details, marks, average, and Pass/Fail.

Handles errors like:

Wrong input (letters instead of numbers)

Missing input

Marks outside 0–100

Searching for non-existing students

Exception Handling Used

Built-in exceptions:
NumberFormatException, NullPointerException

Custom exception:
InvalidMarksException

Keywords used:
try, catch, finally, throw, throws

How to Run
javac *.java
java ResultManager

Conclusion

This project shows how to handle errors in Java using both built-in and custom exceptions, while also managing simple student result data.
