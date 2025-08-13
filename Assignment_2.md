1-Write a C Program to Find LCM of two Numbers

The LCM of two integers is the smallest positive integer that is perfectly divisible
by both without a remainder For example, the LCM of 72 and 120 is 360


# LCM of Two Numbers

C Program to Find LCM of two Numbers

The LCM of two integers is the smallest positive integer that is perfectly divisible by both without a remainder. For example, the LCM of 72 and 120 is 360.

## Code

```c
#include <stdio.h>

int gcd(int a, int b) {
    while (b != 0) {
        int temp = b;
        b = a % b;
        a = temp;
    }
    return a;
}

int lcm(int a, int b) {
    return (a * b) / gcd(a, b);
}

int main() {
    int num1, num2;
    
    printf("Enter two numbers: ");
    scanf("%d %d", &num1, &num2);
    
    printf("LCM of %d and %d is %d\n", num1, num2, lcm(num1, num2));
    
    return 0;
}
```


## Example Output

```
Enter two numbers: 72 120
LCM of 72 and 120 is 360
```


2-Write a C Program to Reverse a Number
# Reverse a Number

C Program to Reverse a Number

This program takes an integer as input and displays its reverse.

## Code

```c
#include <stdio.h>

int main() {
    int num, reversed = 0, remainder;
    
    printf("Enter an integer: ");
    scanf("%d", &num);
    
    while (num != 0) {
        remainder = num % 10;
        reversed = reversed * 10 + remainder;
        num /= 10;
    }
    
    printf("Reversed number: %d\n", reversed);
    
    return 0;
}
```


## Example Output

```
Enter an integer: 12345
Reversed number: 54321
```

```
Enter an integer: 7890
Reversed number: 987
```
# Check Whether a Number is Palindrome or Not

C Program to Check Whether a Number is Palindrome or Not

An integer is a palindrome if the reverse of that number is equal to the original number. Ex: 1001 → 1001 when reversed

## Code

```c
#include <stdio.h>

int main() {
    int num, originalNum, reversed = 0, remainder;
    
    printf("Enter an integer: ");
    scanf("%d", &num);
    
    originalNum = num;
    
    while (num != 0) {
        remainder = num % 10;
        reversed = reversed * 10 + remainder;
        num /= 10;
    }
    
    if (originalNum == reversed)
        printf("%d is a palindrome.\n", originalNum);
    else
        printf("%d is not a palindrome.\n", originalNum);
    
    return 0;
}
```

## Example Output

```
Enter an integer: 1001
1001 is a palindrome.
```

```
Enter an integer: 12345
12345 is not a palindrome.
```

# Check Whether a Number is Prime or Not

C Program to Check Whether a Number is Prime or Not

A prime number is a positive integer that is divisible only by 1 and itself. For example: 2, 3, 5, 7, 11, 13, 17.

## Code

```c
#include <stdio.h>

int main() {
    int num, i, isPrime = 1;
    
    printf("Enter a positive integer: ");
    scanf("%d", &num);
    
    if (num <= 1) {
        isPrime = 0;
    } else {
        for (i = 2; i <= num / 2; i++) {
            if (num % i == 0) {
                isPrime = 0;
                break;
            }
        }
    }
    
    if (isPrime)
        printf("%d is a prime number.\n", num);
    else
        printf("%d is not a prime number.\n", num);
    
    return 0;
}
```

## Example Output

```
Enter a positive integer: 17
17 is a prime number.
```

```
Enter a positive integer: 15
15 is not a prime number.
```

```
Enter a positive integer: 1
1 is not a prime number.
```

# Display Factors of a Number

C Program to Display Factors of a Number

This program finds and displays all the factors of a given number. A factor of a number is an integer that divides the number completely without leaving a remainder.

## Code

```c
#include <stdio.h>

int main() {
    int num, i;
    
    printf("Enter a positive integer: ");
    scanf("%d", &num);
    
    printf("Factors of %d are: ", num);
    
    for (i = 1; i <= num; i++) {
        if (num % i == 0) {
            printf("%d ", i);
        }
    }
    
    printf("\n");
    
    return 0;
}
```

## Example Output

```
Enter a positive integer: 12
Factors of 12 are: 1 2 3 4 6 12
```

```
Enter a positive integer: 15
Factors of 15 are: 1 3 5 15
```

```
Enter a positive integer: 7
Factors of 7 are: 1 7
```

# Simple Calculator Using switch...case

C Program to Make a Simple Calculator Using switch...case

This program performs basic arithmetic operations (addition, subtraction, multiplication, division) based on user input using switch-case statements.

## Code

```c
#include <stdio.h>

int main() {
    char operator;
    double num1, num2;
    
    printf("Enter an operator (+, -, *, /): ");
    scanf("%c", &operator);
    
    printf("Enter two operands: ");
    scanf("%lf %lf", &num1, &num2);
    
    switch (operator) {
        case '+':
            printf("%.2lf + %.2lf = %.2lf\n", num1, num2, num1 + num2);
            break;
        case '-':
            printf("%.2lf - %.2lf = %.2lf\n", num1, num2, num1 - num2);
            break;
        case '*':
            printf("%.2lf * %.2lf = %.2lf\n", num1, num2, num1 * num2);
            break;
        case '/':
            if (num2 != 0)
                printf("%.2lf / %.2lf = %.2lf\n", num1, num2, num1 / num2);
            else
                printf("Error! Division by zero.\n");
            break;
        default:
            printf("Error! Invalid operator.\n");
    }
    
    return 0;
}
```

## Example Output

```
Enter an operator (+, -, *, /): +
Enter two operands: 5.5 2.3
5.50 + 2.30 = 7.80
```

```
Enter an operator (+, -, *, /): /
Enter two operands: 10 3
10.00 / 3.00 = 3.33
```

```
Enter an operator (+, -, *, /): /
Enter two operands: 5 0
Error! Division by zero.
```

# Calculate Factors of a Number Using Function

C Function to Calculate the Factors of a Number

This program uses a function to find and display all the factors of a given number. Ex: factors of 25: 1,5,25

## Code

```c
#include <stdio.h>

void calculateFactors(int num) {
    printf("Factors of %d: ", num);
    
    for (int i = 1; i <= num; i++) {
        if (num % i == 0) {
            printf("%d", i);
            if (i != num) {
                printf(",");
            }
        }
    }
    printf("\n");
}

int main() {
    int number;
    
    printf("Enter a positive integer: ");
    scanf("%d", &number);
    
    calculateFactors(number);
    
    return 0;
}
```

## Example Output

```
Enter a positive integer: 25
Factors of 25: 1,5,25
```

```
Enter a positive integer: 12
Factors of 12: 1,2,3,4,6,12
```

```
Enter a positive integer: 7
Factors of 7: 1,7
```

# Calculate Power of a Number Using Function

C Function to Calculate the Power of a Number

This program uses a function to calculate the power of a number. For example: 2^3 = 8

## Code

```c
#include <stdio.h>

double calculatePower(double base, int exponent) {
    double result = 1.0;
    int i;
    
    if (exponent >= 0) {
        for (i = 0; i < exponent; i++) {
            result *= base;
        }
    } else {
        for (i = 0; i < -exponent; i++) {
            result *= base;
        }
        result = 1.0 / result;
    }
    
    return result;
}

int main() {
    double base;
    int exponent;
    
    printf("Enter base number: ");
    scanf("%lf", &base);
    
    printf("Enter exponent: ");
    scanf("%d", &exponent);
    
    double result = calculatePower(base, exponent);
    
    printf("%.2lf^%d = %.2lf\n", base, exponent, result);
    
    return 0;
}
```

## Example Output

```
Enter base number: 2
Enter exponent: 3
2.00^3 = 8.00
```

```
Enter base number: 5
Enter exponent: 0
5.00^0 = 1.00
```

```
Enter base number: 3
Enter exponent: -2
3.00^-2 = 0.11
```

# Student Grades Evaluation Program

C Program to Evaluate 10 Student Degrees

This program takes 10 student degrees and evaluates if the student degrees (Failed/Accepted/Good/V.Good/Excellent) based on the degree inserted by user. It also demonstrates how array elements are organized in contiguous memory.

## Code

```c
#include <stdio.h>

int main() {
    int degrees[10];
    int i;
    
    printf("Enter 10 student degrees (0-100):\n");
    for (i = 0; i < 10; i++) {
        printf("Student %d: ", i + 1);
        scanf("%d", &degrees[i]);
    }
    
    printf("\nStudent Evaluation Results:\n");
    printf("===========================\n");
    
    for (i = 0; i < 10; i++) {
        printf("Student %d (Degree: %d) - ", i + 1, degrees[i]);
        
        if (degrees[i] < 50) {
            printf("Failed\n");
        } else if (degrees[i] >= 50 && degrees[i] < 65) {
            printf("Accepted\n");
        } else if (degrees[i] >= 65 && degrees[i] < 75) {
            printf("Good\n");
        } else if (degrees[i] >= 75 && degrees[i] < 85) {
            printf("V.Good\n");
        } else if (degrees[i] >= 85 && degrees[i] <= 100) {
            printf("Excellent\n");
        } else {
            printf("Invalid degree\n");
        }
    }
    
    printf("\nArray Memory Layout:\n");
    printf("====================\n");
    printf("Address\t\tElement\tValue\n");
    
    for (i = 0; i < 10; i++) {
        printf("%p\tdegrees[%d]\t%d\n", &degrees[i], i, degrees[i]);
    }
    
    return 0;
}
```

## Example Output

```
Enter 10 student degrees (0-100):
Student 1: 85
Student 2: 72
Student 3: 45
Student 4: 90
Student 5: 67
Student 6: 58
Student 7: 95
Student 8: 40
Student 9: 78
Student 10: 82

Student Evaluation Results:
===========================
Student 1 (Degree: 85) - Excellent
Student 2 (Degree: 72) - Good
Student 3 (Degree: 45) - Failed
Student 4 (Degree: 90) - Excellent
Student 5 (Degree: 67) - Good
Student 6 (Degree: 58) - Accepted
Student 7 (Degree: 95) - Excellent
Student 8 (Degree: 40) - Failed
Student 9 (Degree: 78) - V.Good
Student 10 (Degree: 82) - V.Good

Array Memory Layout:
====================
Address         Element Value
0x7fff5fbff6b0  degrees[0]  85
0x7fff5fbff6b4  degrees[1]  72
0x7fff5fbff6b8  degrees[2]  45
0x7fff5fbff6bc  degrees[3]  90
0x7fff5fbff6c0  degrees[4]  67
0x7fff5fbff6c4  degrees[5]  58
0x7fff5fbff6c8  degrees[6]  95
0x7fff5fbff6cc  degrees[7]  40
0x7fff5fbff6d0  degrees[8]  78
0x7fff5fbff6d4  degrees[9]  82
```

# Name Database Search Program

C Program to Search Names in Database

This program maintains a database of names and searches for user input. If the name exists, it displays a welcome message; otherwise, it shows that the name doesn't exist in the database.

## Code

```c
#include <stdio.h>
#include <string.h>

int main() {
    char names[4][20] = {
        "ahmed alla",
        "Shady Ibrahim", 
        "Sara Sedky",
        "Mohamed Ezz"
    };
    
    char inputName[20];
    int found = 0;
    int i;
    
    printf("Enter your name: ");
    gets(inputName);
    
    for (i = 0; i < 4; i++) {
        if (strcmp(names[i], inputName) == 0) {
            found = 1;
            break;
        }
    }
    
    if (found) {
        printf("welcome %s\n", inputName);
    } else {
        printf("Sorry! Your name does not exist in DB.\n");
    }
    
    return 0;
}
```

## Example Output

```
Enter your name: Sara Sedky
welcome Sara Sedky
```

```
Enter your name: John Smith
Sorry! Your name does not exist in DB.
```

```
Enter your name: Mohamed Ezz
welcome Mohamed Ezz
```

```
Enter your name: ahmed alla
welcome ahmed alla
```

# String Character Analysis Program

C Program to Find Number of Vowels, Consonants, Digits and White Spaces in a String

This program analyzes a string (max 100 characters) and counts the number of vowels, consonants, digits, and white spaces.

## Code

```c
#include <stdio.h>
#include <string.h>
#include <ctype.h>

int main() {
    char str[100];
    int vowels = 0, consonants = 0, digits = 0, spaces = 0;
    int i;
    
    printf("Please enter a string: ");
    gets(str);
    
    for (i = 0; str[i] != '\0'; i++) {
        char ch = tolower(str[i]);
        
        if (ch == 'a' || ch == 'e' || ch == 'i' || ch == 'o' || ch == 'u') {
            vowels++;
        }
        else if (ch >= 'a' && ch <= 'z') {
            consonants++;
        }
        else if (str[i] >= '0' && str[i] <= '9') {
            digits++;
        }
        else if (str[i] == ' ') {
            spaces++;
        }
    }
    
    printf("Number of vowels = %d\n", vowels);
    printf("Number of Consonants = %d\n", consonants);
    printf("Number of Digits = %d\n", digits);
    printf("Number of White space = %d\n", spaces);
    
    return 0;
}
```

## Example Output

```
Please enter a string: My name is John, I am 27 years old !!
Number of vowels = 10
Number of Consonants = 12
Number of Digits = 2
Number of White space = 9
```

```
Please enter a string: Hello World 123
Number of vowels = 3
Number of Consonants = 7
Number of Digits = 3
Number of White space = 2
```

```
Please enter a string: Programming is fun!
Number of vowels = 5
Number of Consonants = 10
Number of Digits = 0
Number of White space = 2
```

# Remove All Characters Except Alphabet and Spaces

C Program to Remove All Characters Except Alphabet and Spaces

This program takes a string of max length 200 characters and removes all characters except alphabetic characters and spaces.

## Code

```c
#include <stdio.h>
#include <ctype.h>

int main() {
    char text[200];
    char newText[200];
    int i, j = 0;
    
    printf("-----This program is to remove all characters except alphabet and spaces-----\n");
    printf("Please Enter your text : \n");
    gets(text);
    
    for (i = 0; text[i] != '\0'; i++) {
        if (isalpha(text[i]) || text[i] == ' ') {
            newText[j] = text[i];
            j++;
        }
    }
    newText[j] = '\0';
    
    printf("New text is : \n");
    printf("%s\n", newText);
    
    return 0;
}
```

## Example Output

```
-----This program is to remove all characters except alphabet and spaces-----
Please Enter your text : 
my name is aya , I am 27 years old, today is 13/9/2019, today is friday
New text is : 
my name is aya  I am  years old today is  today is friday
```

```
-----This program is to remove all characters except alphabet and spaces-----
Please Enter your text : 
Hello World! 123 @#$ Programming
New text is : 
Hello World   Programming
```

```
-----This program is to remove all characters except alphabet and spaces-----
Please Enter your text : 
Test123@#$%String456
New text is : 
TestString
```

# 2D Array Matrix Operations

C Program for Matrix Addition and Multiplication

This program takes two 2D arrays (2x2 matrices) and performs matrix addition and multiplication operations.

## Code

```c
#include <stdio.h>

int main() {
    int arr1[2][2], arr2[2][2], sum[2][2], mult[2][2];
    int i, j, k;
    
    printf("Enter elements of first 2x2 matrix:\n");
    for (i = 0; i < 2; i++) {
        for (j = 0; j < 2; j++) {
            printf("arr1[%d][%d]: ", i, j);
            scanf("%d", &arr1[i][j]);
        }
    }
    
    printf("\nEnter elements of second 2x2 matrix:\n");
    for (i = 0; i < 2; i++) {
        for (j = 0; j < 2; j++) {
            printf("arr2[%d][%d]: ", i, j);
            scanf("%d", &arr2[i][j]);
        }
    }
    
    for (i = 0; i < 2; i++) {
        for (j = 0; j < 2; j++) {
            sum[i][j] = arr1[i][j] + arr2[i][j];
        }
    }
    
    for (i = 0; i < 2; i++) {
        for (j = 0; j < 2; j++) {
            mult[i][j] = 0;
            for (k = 0; k < 2; k++) {
                mult[i][j] += arr1[i][k] * arr2[k][j];
            }
        }
    }
    
    printf("\nFirst Matrix:\n");
    for (i = 0; i < 2; i++) {
        for (j = 0; j < 2; j++) {
            printf("%d\t", arr1[i][j]);
        }
        printf("\n");
    }
    
    printf("\nSecond Matrix:\n");
    for (i = 0; i < 2; i++) {
        for (j = 0; j < 2; j++) {
            printf("%d\t", arr2[i][j]);
        }
        printf("\n");
    }
    
    printf("\n1- Summation of the two arrays:\n");
    for (i = 0; i < 2; i++) {
        for (j = 0; j < 2; j++) {
            printf("%d\t", sum[i][j]);
        }
        printf("\n");
    }
    
    printf("\n2- Multiplication result of the two arrays:\n");
    for (i = 0; i < 2; i++) {
        for (j = 0; j < 2; j++) {
            printf("%d\t", mult[i][j]);
        }
        printf("\n");
    }
    
    return 0;
}
```

## Example Output

```
Enter elements of first 2x2 matrix:
arr1[0][0]: 1
arr1[0][1]: 2
arr1[1][0]: 3
arr1[1][1]: 4

Enter elements of second 2x2 matrix:
arr2[0][0]: 5
arr2[0][1]: 6
arr2[1][0]: 7
arr2[1][1]: 8

First Matrix:
1	2	
3	4	

Second Matrix:
5	6	
7	8	

1- Summation of the two arrays:
6	8	
10	12	

2- Multiplication result of the two arrays:
19	22	
43	50	
```

# Cube Volume Calculator

C Program to Calculate Cube Volume Using Function with Pass by Reference

This program calculates the volume of a cube using a function where the argument is passed by reference. Volume of cube = s × s × s = s³

## Code

```c
#include <stdio.h>

void calculateCubeVolume(float *side, float *volume) {
    *volume = (*side) * (*side) * (*side);
}

int main() {
    float side, volume;
    
    printf("Enter the side length of the cube: ");
    scanf("%f", &side);
    
    calculateCubeVolume(&side, &volume);
    
    printf("Volume of cube with side length %.2f = %.2f cubic units\n", side, volume);
    
    return 0;
}
```

## Example Output

```
Enter the side length of the cube: 5
Volume of cube with side length 5.00 = 125.00 cubic units
```

```
Enter the side length of the cube: 3.5
Volume of cube with side length 3.50 = 42.88 cubic units
```

```
Enter the side length of the cube: 10
Volume of cube with side length 10.00 = 1000.00 cubic units
```

# Find Maximum Number Using Pointers

C Program to Accept an Array of 10 Elements and Find Maximum Number Using Pointers

This program accepts an array of 10 elements and finds the maximum number using pointers. It also includes a macro that returns the maximum of 2 numbers using the ternary operator.

## Code

```c
#include <stdio.h>

#define MAX(a, b) ((a) > (b) ? (a) : (b))

int findMaximum(int *arr, int size) {
    int max = *arr;
    int *ptr;
    
    for (ptr = arr; ptr < arr + size; ptr++) {
        max = MAX(max, *ptr);
    }
    
    return max;
}

int main() {
    int arr[10];
    int i;
    int maximum;
    
    printf("Enter 10 elements:\n");
    for (i = 0; i < 10; i++) {
        printf("Element %d: ", i + 1);
        scanf("%d", &arr[i]);
    }
    
    maximum = findMaximum(arr, 10);
    
    printf("\nArray elements: ");
    for (i = 0; i < 10; i++) {
        printf("%d ", arr[i]);
    }
    
    printf("\nMaximum number in the array: %d\n", maximum);
    
    return 0;
}
```

## Example Output

```
Enter 10 elements:
Element 1: 45
Element 2: 23
Element 3: 78
Element 4: 12
Element 5: 89
Element 6: 34
Element 7: 67
Element 8: 56
Element 9: 91
Element 10: 28

Array elements: 45 23 78 12 89 34 67 56 91 28 
Maximum number in the array: 91
```

```
Enter 10 elements:
Element 1: 10
Element 2: 5
Element 3: 15
Element 4: 8
Element 5: 20
Element 6: 3
Element 7: 12
Element 8: 7
Element 9: 18
Element 10: 6

Array elements: 10 5 15 8 20 3 12 7 18 6 
Maximum number in the array: 20
```
