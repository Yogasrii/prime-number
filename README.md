# Prime Number Checker in Python

This repository contains a simple Python program to check whether a given number is prime or not.

## What is a Prime Number?

A prime number is a natural number greater than 1 that has exactly two factors:

* 1
* The number itself

### Examples

* Prime Numbers: 2, 3, 5, 7, 11, 13
* Non-Prime Numbers: 4, 6, 8, 9, 10

## Program Features

* Accepts user input
* Checks whether the number is prime
* Displays the result clearly
* Beginner-friendly Python code

## Code

```python
num = int(input("Enter a number: "))

if num > 1:
    for i in range(2, num):
        if num % i == 0:
            print("Not Prime")
            break
    else:
        print("Prime")
else:
    print("Not Prime")
```

## Sample Output

### Input

```
Enter a number: 7
```

### Output

```
Prime
```

### Input

```
Enter a number: 10
```

### Output

```
Not Prime
```

## Technologies Used

* Python 3

## Author

Yogasrii Deenathayalan
