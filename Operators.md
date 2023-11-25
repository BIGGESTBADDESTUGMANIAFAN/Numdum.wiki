# Operators
Numdum includes the following operators:

	SET
	ADD
 	SUB
	MUL
	DIV
 	INPUT
	INPUTR
 	OUTPUT
	OUTPUTR

Of which can be split into Operators and User interactions.

## Operators
SET, ADD, SUB, MUL and DIV are the five operators in numdum.
All operators follow the following syntax:
> OPERATOR{left}AND{right}

with the exception of the SET operator using the following syntax:
> SET{left}TO{right}

Operators set the left variable's value to another value, in proportion to the left and right values.
The equation for all operators is as follows:

	SET: left = right
 	ADD: left = left + right
	SUB: left = left - right
 	MUL: left = left x right
	DIV: left = left ÷ right

## User interactions
User interactions are the four keywords (INPUT, INPUTR, OUTPUT, OUTPUTR) that allow for input to be taken from the person running the script, and all follow the following syntax:
> KEYWORD{variable}

Each user interaction keyword does the following:

	OUTPUT{variable} 

Prints one character to the console, being the value of variable converted to a character from an ASCII code

	OUTPUTR{variable} 

Prints a number to the console, being the value of variable.

Each user interaction keyword does the following:

	INPUT{variable} 

Sets the value of variable to the next character inputted by the user, converted to an ASCII code. It will echo the inputted character back to the console

	INPUTR{variable} 

Sets the value of variable to a number inputted by user. The number can be signed and decimal. The number will be echoed without a trailing newline. If the user inputs a non-valid number, they will be alerted and prompted to reinput a new value until a valid number is entered.