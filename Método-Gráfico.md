# Método Gráfico

darle valores a X y graficar

In [1]:
import numpy as np
import matplotlib.pyplot as plt

def y(x):
    return 1-(400/(9.81)*(3*x + (x**2/2))**3)*(3+x)

In [2]:
xarray = np.linspace (0,2,100)
print(xarray)

yarray=np.zeros(100)
print(yarray)

for i in range(len(xarray)):
    yarray[i]=(y(xarray[i]))
print(yarray)

plt.plot(xarray,yarray)
plt.grid()
plt.show()
