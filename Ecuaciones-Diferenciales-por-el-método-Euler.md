# Ecuaciones Diferenciales por el método Euler

# EDO dx/dy=e**x condiciones iniciales y(0)=1
import numpy as np
import math
import matplotlib.pyplot as plt
n=5
a=0
b=5 # propuesto
h=abs(a-b)/(n-1)
x=np.linspace(a,b,n)
y0=1

def fprima(x,y):
    return math.exp(x)

def euler(h,x,y0):
    y=[]
    y.append(y0)
    for i in range(1,len(x)):
        y.append(y[i-1]+h*fprima(x[i-1],y[i-1]))
    return y

y=euler(h,x,y0)
print(y)

plt.plot(x,y)
plt.plot(x,[math.exp(xi)for xi in x],'r')
0.861 seconds
[1, 2.25, 6.612928696827302, 21.841046147706642, 74.99239864778512]