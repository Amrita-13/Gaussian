# Gaussian Elimination

## AIM:
To write a program to find the solution of a matrix using Gaussian Elimination.

## Equipments Required:
1. Hardware – PCs
2. Anaconda – Python 3.7 Installation / Moodle-Code Runner

## Algorithm
```
1. **Start the program**.
2. **Import** the necessary libraries: `numpy` (for matrix operations) and `sys` (for handling the divide-by-zero exit), and set the environment variable to limit threads.
3. **Read the number of unknowns** `n` (the size of the square matrix).
4. **Initialize** a zero matrix `a` of size `n x (n+1)` (this is the augmented matrix) and a zero array `x` of size `n` (to store the solution).
5. **Read the augmented matrix**: Iterate through `n` rows and `n+1` columns using nested loops, converting each input to a float and storing it in `a[i][j]`.

### Forward Elimination
6. **Iterate through the pivot rows** `i` from `0` to `n-1`:
   - **Check for zero pivot**: If `a[i][i] == 0.0`, terminate the program with the error `'Divide by zero detected!'`.
   - **Eliminate the variable**: Iterate through the rows `j` from `i+1` to `n-1`:
     - Calculate the multiplier `r = a[j][i] / a[i][i]`.
     - **Update the rows**: Iterate through columns `k` from `0` to `n` and perform `a[j][k] = a[j][k] - r * a[i][k]`.

### Back Substitution
7. **Solve for the last variable**: Set `x[n-1] = a[n-1][n] / a[n-1][n-1]`.
8. **Iterate backwards** from `i = n-2` down to `0`:
   - Initialize `x[i] = a[i][n]`.
   - Subtract the products of the known solutions: for `j` from `i+1` to `n-1`, update `x[i] = x[i] - a[i][j] * x[j]`.
   - **Normalize**: Divide by the diagonal element: `x[i] = x[i] / a[i][i]`.
9. **Display the results**: Loop `i` from `0` to `n` and print `X0, X1, ...` with 2 decimal places.
10. **Stop the program**.
``` 

## Program:
```
/*
Program to find the solution of a matrix using Gaussian Elimination.
Developed by: Amrita B S
RegisterNumber:212225100002
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
import sys
n=int(input())
a=np.zeros((n,n+1))
x=np.zeros(n)
for i in range(n):
    for j in range(n+1):
        a[i][j]=float(input())
for i in range(n):
    if a[i][i]==0.0:
        sys.exit('Divide by zero detected!')
    for j in range(i+1,n):
        r=a[j][i]/a[i][i]
        for k in range(n+1):
            a[j][k]=a[j][k]-r*a[i][k]
x[n-1]=a[n-1][n]/a[n-1][n-1]
for i in range(n-2,-1,-1):
    x[i]=a[i][n]
    for j in range(i+1,n):
        x[i]=x[i]-a[i][j]*x[j]
    x[i]=x[i]/a[i][i]
for i in range(n):
    print("X"+str(i)+' = %0.2f'%(x[i]), end=' ')
*/
```

## Output:
<img width="1302" height="856" alt="image" src="https://github.com/user-attachments/assets/194941b7-9b97-462a-ade7-ac9df00f54fe" />



## Result:
Thus the program to find the solution of a matrix using Gaussian Elimination is written and verified using python programming.

