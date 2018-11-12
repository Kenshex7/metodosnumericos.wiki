# Dado un rango inicial donde haya cambio de signo, dividir el rango por mitad hasta encontrar la raiz

`Dado un rango inicial donde haya cambio de signo, dividir el rango por mitad hasta encontrar la raiz

In [20]:
import math
import matplotlib.pyplot as plt
import numpy as np
def fun(x):
    return 1-(((400)*(3+x))/((9.81)*(3*x+(x**2)/2)**3))
In [21]:
print(fun(14))
0.9997473869407965
In [23]:
#Elegir valores iniciales x0 y x1
#Donde haya un cambio de signo
xarray=np.linspace(10,25,100)
yarray=np.zeros(100)
for i in range(100):
    yarray[i]=fun(xarray[i])
plt.plot(xarray,yarray)
plt.grid()

x0=0.5
x1=2.5
for i in range(10):
    f0=fun(x0)
    f1=fun(x1)
    if(f0*f1>0):
        print("no hay raíz en este rango")
        break
    x=(x0+x1)/2
    fx=fun(x)
    if(fx*f1<0):
        x0=x
    else:
        x1=x
    if abs(fx)<0.01:
        break
print("la raiz es %.5f"%x0)
la raiz es 1.50000
`