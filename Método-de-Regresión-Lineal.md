# Método de Regresión Lineal
Este método sirve para encontrar la pendiente que es una linea que tiende a ser un resultado aproximado a los valores reales que proporciona un estudio.
En la regresión polinomial lo que encontramos es más bien una función que se ajuste suficiente a los puntos.
```
def regPolinomial(grado, x, y):
    grado += 1
    A = createMatrix(grado,grado)
    for i in range(grado):
        for j in range(grado):
            A[i][j] = sum( xi**(i+j) for xi in x)
    C = createMatrix(grado,1)
    for i in range(grado):
        C[i][0] = sum((xi**i)*yi for xi,yi in zip(x,y))
    invA = getMatrizInversa(A)
    return multMatrix(invA,C)
```

```
def evalPolinomio(coef,x):
    y = []
    coef = np.asarray(coef)
    for i in range(len(x)):
        y.append(0)
        for c in range(len(coef)):
            y[i] += (x[i]**c) * coef[c]
    return y
```

```
x = [8, 16, 24, 32] #gradoMAX X-1
y = [4.1, 4.5, 5.1, 6.1]
plt.plot(x,y,'rx')
#plt.show()

coef = regPolinomial(3, x, y) #aqui se cambia para el grado de la funcion a buscar
print(coef)

x2 = np.linspace(0,40,100)
y2 = evalPolinomio(coef,x2)
plt.plot(x2,y2)
plt.show()

yesp = evalPolinomio(coef,[12])
print("Rendimiento con 12 m3 de agua --> ", yesp[0][0])
```

```
[[3.7000000000011823], [0.05833333333328028], [-0.0015624999999914735], [6.510416666660745e-05]]
```