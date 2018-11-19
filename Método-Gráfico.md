# Método Gráfico

Este es el método más sencillo se trata de un método en el que se toman los valores de _x_ y se grafica la función.

En la gráfica con la vista se obtiene por tanteo la raíz donde se encuentre más cerca la función del cero.
```
def y(x):
    return 1-(400/(9.81)*(3*x + (x**2/2))**3)*(3+x)
```

```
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
```
