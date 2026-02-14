# Gaussian Elimination
## Name: ROSHINI A
## RegisterNumber: 212224230233

## AIM:
To write a program to find the solution of a matrix using Gaussian Elimination.

## Equipments Required:
1. Hardware – PCs
2. Anaconda – Python 3.7 Installation / Moodle-Code Runner

## Algorithm
## Step 1: 
        Start

## Step 2: 
        Read the number of variables n.

## Step 3: 
        Read the augmented matrix A of size n × (n+1).

## Step 4: 
        Perform Forward Elimination

## Program:
```
/*
Program to find the solution of a matrix using Gaussian Elimination.
Developed by: ROSHINI A
RegisterNumber: 212224230233
*/
```
```
import numpy as np
n=int(input())
a,b=[],[]
for i in range(n):
    t=[]
    for j in range(n):
        t.append(int(input()))
    a.append(t)
    b.append(int(input()))
n=len(b)
x=[0]*n
for k in range(n):
    for i in range(k+1,n):
        factor=a[i][k]/a[k][k]
        for j in range(k,n):
            a[i][j]=a[i][j]-factor*a[k][j]
        b[i]=b[i]-factor*b[k]
    for i in range(n-1,-1,-1):
        sum_ax=0
        for j in range(i+1,n):
            sum_ax+=a[i][j]*x[j]
        x[i]=(b[i]-sum_ax)/a[i][i]
for i in range(len(x)):
    print(f"X{i} = {x[i]:.2f}",end=" ")
```

## Output:
<img width="929" height="464" alt="image" src="https://github.com/user-attachments/assets/775fee02-23cf-4efd-932f-77ca569cd2ae" />





## Result:
Thus the program to find the solution of a matrix using Gaussian Elimination is written and verified using python programming.
