# Método de Interpolación Polinomial

Este método lo que busca es encontrar los valores dentro de un rango en el que se conocen los extremos.
Primero se tiene un sistema de ecuaciones en los que se ponen los valores de cada _x_ que se desean ver con el exponente de 0 hasta _n_ que es el numero de elementos del polinomio en una matriz.

Despúes resolvemos la matriz por medio del método de la matriz inversa con elementos del código de matriz inversa. Y estos valores se pueden utilizar para interpolar en cualquier valor de _x_.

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
x = [1950,1960,1970,1980,1990,2000]
y = createMatrix(6,1,0)
y[0] = [123500]
y[1] = [131200]
y[2] = [150700]
y[3] = [141300]
y[4] = [203200]
y[5] = [240500]
n = 6
A = createMatrix(n,n,0)
for i in range(n):
    for j in range(n):
        A[i][j] = x[i]**j
print(A)

invA = getMatrizInversa(A)
B = multMatrix(invA,y)

print(B)
plt.plot(x,y,'ro')
x2 = np.linspace(1950, 2000, 100)
y2 = evalPolinomio(B, x2)
plt.plot(x2,y2)
plt.show()
```
```
[[1, 1950, 3802500, 7414875000, 14459006250000, 28195062187500000], [1, 1960, 3841600, 7529536000, 14757890560000, 28925465497600000], [1, 1970, 3880900, 7645373000, 15061384810000, 29670928075700000], [1, 1980, 3920400, 7762392000, 15369536160000, 30431681596800000], [1, 1990, 3960100, 7880599000, 15682392010000, 31207960099900000], [1, 2000, 4000000, 8000000000, 16000000000000, 32000000000000000]]
[[841954803085500.5], [-2132601323839.167], [2160633561.208335], [-1094493.2999999993], [277.2079166666668], [-0.02808333333333333]]
```
![Interpolación Polinómica](https://raw.githubusercontent.com/Kenshex7/metodosnumericos/master/Interpolaci%C3%B3n%20polin%C3%B3mica.PNG)