
# Overview
Teaches the basics of the programming language Python. Specifically, printing to the screen, expressions, data types, string concatenation, and storing values into variables. 

# New Concepts
### Printing on the Screen
We are going to want to display text on the screen. The way we do that is by the use of a Python function called print(). We can print strings such as

```python
print("Hello World")
```
Output:

`>> Hello World` 

### Expressions
When coding in Python, there are both logical operators and mathematical operators that we can utilize for expressions.
First, let us take a look at logical operators, which enable the code to make decisions based on the conditions provided by logic statements; statements or expressions created using logic operators. 

Colons can be used to align columns.

| Operator        | Name           | Description  | Example |
| :-------------: |:--------------:| -------------| ------- |
| +               | right-aligned  | $1600        |         |
| -               | centered       |   $12        |         |
| *               | are neat       |    $1        |         |
| /               | right-aligned  | $1600        |         |
| //              | centered       |   $12        |         |
| **              | are neat       |    $1        |         |
| %               | right-aligned  | $1600        |         |

"="

* Assigns a variable to a value

* Example: 
```python
x = 1 # Assigns the value ‘1’ to the variable x

y = 2 # Assigns the value '2' to the variable y

print(x)
print(y)
```
Output:
```
>> 1
>> 2
```

"=="

* Tests a value

* Example: 
```python
x == y # Tests if the value in the variable x
       # is equal to the value in the variable y
print(x == y) # Should return false because x = 1 and y = 2
```
Output:

`>> false`

"!="

* “Not equal”

* Example: 
```python
x != y # Tests if the value in x is NOT equal to the value in y
```

">" 

* Tests if the left value is greater than the value on the right

* Example: 
```python
x > y # Tests if the value in x is greater than the value in y
```

">="

* Tests if the left value is greater than OR equal to the value on the right

* Example: 
```python
x >= y # Tests if the value in x is greater than OR equal to the value in y
```

"<"

* Tests if the left value is less than the value on the right

* Example 
```python
x < y # Tests if the value in x is less than the value in y
```

"<="

* Tests if the left value is less than OR equal to the value on the right

* Example: 
```python
x <= y # Tests if the value in x is less than OR equal to the value in y
```

Now for mathematical operators, which let the code perform mathematical expressions, such as addition, subtraction, multiplication, division, and much more.

"+"
* Performs addition
```python
print(2+2)
````
Output:
`>> 4`

"-"
* Performs subtraction
```python
print(4-2)
```
Output:
`>> 2`

"*"
* Performs multiplication
```python
print(9*9)
```
Output
`>> 81`

"**"
* Creates an exponent
```python
print(2**3) # prints 2^3
```
Output:
`>> 8`

"/"
* Performs division
```python
print(6/3)
```
Output:
`>> 2`

"//"
* Performs integer division (truncates the final value)
```python
print(7/2) # Truncates the decimal that is created from this expression
```
Output:
`>> 3`
* 7 divided by 2 is 3.5, but integer division will truncate the decimal, whether it be 3.1 or 3.9, // will make it 3

"%"
* Performs modulus (finds the remainder)
```python
print(7%3) #Prints the remainder of this expression`
```
Output:
`>> 1`

### Data Types
Data types refer to the kind of information that is being stored into a variable. There are three types of data types we will be focusing on for now: ints, floats, and Strings.
##### INTS
An int type variable stores an integer; a whole number.
```python
x=5 #Here, x is a variable with the data type int
```

##### FLOATS
A float type variable stores a decimal.
```python
x=4.2 #This time, x is a decimal, so it is of the data type float
```

##### STRINGS
A string type variable stores letters, or text.
```python
x="Hello World" #When storing a string, we use quotes, and here, x stores the string "Hello World"
```

### String Concatenation
String concatenation is when you combine two strings to make a single string.
```python
x="Hello"
y="World"
print(x+y)
```
Output `>> HelloWorld`

### Storing Values in Variables
We can store certain values into variables using the logical operator "=" as shown in the previous examples.
```python
x=3 #The "=" assigns the value 3 to the variable x,
    #And now when we call x, it represents the value 3
y=2.5 #And here, "=" assigns the value 2.5 to the variable y
      #Now when we call y, it represents the value 2.5
```

# Let's Get Started
### Step 1: Let's Put Everything Together!
TBA
