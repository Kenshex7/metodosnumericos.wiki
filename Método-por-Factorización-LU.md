#Método por Factorización LU

En este método se hace algo parecido al método de Eliminación gaussiana, solo que en ese método se guardan los factores que se utilizan en las filas anteriores en otra matriz inicializada con diagonal en 1 y los demás 0's.

Después se evalúa la matriz de los factores, matriz **L**, con los resultados iniciales de las ecuaciones.
Finalmente se sustituyen los valores resultantes de las variables obtenidos con la matriz **L** y se despejan en la matriz **U** que es la matriz principal en la cual se hacen las operaciones fundamentales.
```
U = createMatrix(3,3)
U[0] = [1,0,3]
U[1] = [2,1,0]
U[2] = [1,1,1]

L = createMatrix(3,3)
for i in range(len(L)):
    L[i][i]=1

print("L:")
for fila in range(len(L)):
    print(L[fila])

for i in range(3):
    #print("HI")
    a = U[i][i]
    if a==0:
        print("La matrix no tiene LU")
        break
    for j in range(i+1,3):
        b = U[j][i]
        c = -1*b/a
        L[j][i] = -1*c
        T = createMatrix(1,3)
        for k in range(3):
            T[0][k] = c * U[i][k]
        for k in range(3):
            U[j][k] += T[0][k]

```
```
print("\nSolucion L:")
for fila in range(len(L)):
    print(L[fila])

z = createMatrix(3,1,0)
c = createMatrix(3,1,0)
c[0] = [19]
c[1] = [27]
c[2] = [20]

for i in range(3):
    z[i][0] = c[i][0]
    for j in range(3):
        if i==j:
            break
        z[i][0] -= L[i][j]*z[j][0]
```

```
print("\nSolucion Z:")
for fila in range(len(z)):
    print(z[fila])

b = createMatrix(3,1)

for i in range(2,-1,-1):
    b[i][0] = z[i][0]
    for j in range(2,-1,-1):
        if i==j:
            b[i][0] = b[i][0]/U[i][j]
            break
        b[i][0] -= U[i][j]*b[j][0]

print("\nSolucion B:")
for fila in range(len(b)):
    print(b[fila])
```

```
L:
[1, 0, 0]
[0, 1, 0]
[0, 0, 1]

Solucion L:
[1, 0, 0]
[2.0, 1, 0]
[1.0, 1.0, 1]

Solucion Z:
[19]
[-11.0]
[12.0]

Solucion B:
[10.0]
[7.0]
[3.0]
```