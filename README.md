# C-Activity
# C Programming Lab Programs

## Program 1: Print All Prime Numbers Between Two Limits

**Question:** Write a C program to print all prime numbers between two limits.

### Code
```c
#include <stdio.h>

int isPrime(int n) {
    if (n < 2) return 0;
    for (int i = 2; i * i <= n; i++)
        if (n % i == 0) return 0;
    return 1;
}

int main() {
    int lower = 1, upper = 50;
    printf("Prime numbers between %d and %d:\n", lower, upper);
    for (int i = lower; i <= upper; i++)
        if (isPrime(i)) printf("%d ", i);
    printf("\n");
    return 0;
}
```

### Output
```
Prime numbers between 1 and 50:
2 3 5 7 11 13 17 19 23 29 31 37 41 43 47
```

---

## Program 2: Count the Number of Digits in a Number

**Question:** Write a C program to count the number of digits in a number.

### Code
```c
#include <stdio.h>

int main() {
    long long n = 123456789;
    int count = 0;
    long long temp = n;
    if (n == 0) { count = 1; }
    else {
        while (temp != 0) { temp /= 10; count++; }
    }
    printf("Number: %lld\nNumber of digits: %d\n", n, count);
    return 0;
}
```

### Output
```
Number: 123456789
Number of digits: 9
```

---

## Program 3: Print the Alphabet S in N x N Matrix

**Question:** Write a C program to print the alphabet S in n x n matrix.

### Code
```c
#include <stdio.h>

int main() {
    int n = 7;
    printf("Alphabet S in %dx%d matrix:\n", n, n);
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < n; j++) {
            if (i == 0 && j >= 1 && j <= n-2) printf("*");
            else if (i == n/2 && j >= 1 && j <= n-2) printf("*");
            else if (i == n-1 && j >= 1 && j <= n-2) printf("*");
            else if (i > 0 && i < n/2 && j == 1) printf("*");
            else if (i > n/2 && i < n-1 && j == n-2) printf("*");
            else printf(" ");
        }
        printf("\n");
    }
    return 0;
}
```

### Output
```
Alphabet S in 7x7 matrix:
 ***** 
 *     
 *     
 ***** 
     * 
     * 
 ***** 
```

---

## Program 4: Print Pyramid Pattern

**Question:** Write a C program to print the pyramid pattern:
```
   *
  ***
 *****
*******
```

### Code
```c
#include <stdio.h>

int main() {
    int n = 4;
    printf("Pyramid Pattern (%d rows):\n", n);
    for (int i = 1; i <= n; i++) {
        for (int sp = n - i; sp > 0; sp--) printf(" ");
        for (int j = 1; j <= (2*i-1); j++) printf("*");
        printf("\n");
    }
    return 0;
}
```

### Output
```
Pyramid Pattern (4 rows):
   *
  ***
 *****
*******
```

---

## Program 5: Find GCD of Two Numbers Using Loop

**Question:** Write a C program to find GCD of two numbers using loop.

### Code
```c
#include <stdio.h>

int main() {
    int a = 48, b = 18;
    int x = a, y = b;
    while (y != 0) {
        int temp = y;
        y = x % y;
        x = temp;
    }
    printf("GCD of %d and %d = %d\n", a, b, x);
    return 0;
}
```

### Output
```
GCD of 48 and 18 = 6
```
