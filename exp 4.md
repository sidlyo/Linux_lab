---
title: exp 4
updated: 2025-12-02 10:26:33Z
created: 2025-12-02 10:23:28Z
latitude: 30.31649450
longitude: 78.03219180
altitude: 0.0000
---

## Experiment [4]: [Bash Scripting]
### Name: Sidhaant Singh Jyrwa, Roll No.: 590029111, Date: 2025-09-04
### AIM: 
* [To Learn Basics of Bash Scripting.]

### Requirements:
* [Any Linux Distro, any kind of text editor (vs code, vim, notepad, nano, etc)]

### Theory: 
* [Learning the basics of bash scripting.]

## Procedure & Observations

## Exercise 1: [Hello World Script]

## Task Statement: 
* [Basic Usage of Shell Scripts]

## Explanation: 
* [Writing Begginer level Shell Scripts]

## Command(s):
```
#!/bin/bash
echo "Hello, World!"

```

#### Output:
![7f5150029d667d3a541f6349a1545738.png](../_resources/7f5150029d667d3a541f6349a1545738.png)

## Exercise 2: [Personalized Greeting Script]

## Task Statement: 
* [Basic Shell Script to callout user defined function.]

## Explanation: 
* [This Shell script will take input from user and store it in a variable and then call the variable which will output the stored value.]

## Command(s):
```
#!/bin/bash
echo "What is your name?"
read name
echo "Hello, $name! Welcome to Shell Scripting."

``` 

## Output:
![3802c1d02ca3452f58ee4ee5fd75ba2e.png](../_resources/3802c1d02ca3452f58ee4ee5fd75ba2e.png)

## Exercise 3: [Arithmetic Operations in Shell Scripting]

## Task Statement:
* [Using Basic Arithmetic Operations in Shell Scripts]

## Command(s):
```

#!/bin/bash
echo "Enter first number: "
read num1
echo "Enter second number: "
read num2

echo "Addition: $((num1 + num2))"
echo "Subtraction: $((num1 - num2))"
echo "Multiplication: $((num1 * num2))"
echo "Division: $((num1 / num2))"

```

## Output:
![1d981c53a05c59318488bd025c5aea47.png](../_resources/1d981c53a05c59318488bd025c5aea47.png)

## Exercise 4:
* [Voting Eligibility]

## Task Statement:
* [Using Conditionals in Shell script ]

## Command(s):
```
#!/bin/bash
echo "What is your age?"
read age
if [ $age -ge 18 ]; then
    
    echo "You are eligible to vote!"
    
else 
    echo "You are not eligible to vote!"

fi

```

## Output:
![f8ab4ab695cc1367ae7a316b51b68344.png](../_resources/f8ab4ab695cc1367ae7a316b51b68344.png)

## Result
* The Exercises were successfully completed for Basic Shell Scripting