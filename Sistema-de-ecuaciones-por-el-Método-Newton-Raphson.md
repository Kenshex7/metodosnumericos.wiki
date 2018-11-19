#Sistema de ecuaciones por el método newton Raphshon

```
def dudx(x):
    return 2*x
def dudy(y):
    return 2*y
def dvdx(x):
    return 2*x
def dvdy(y):
    return 2*y
```
Estas funciones regresan la derivada de cada función.
```
def u():
    return x**2 + y**2 -10
def v():
    return x**2 - y**2 -1
```

```
J = [[dudx,dudy],[dvdx,dvdy]]
F = [[u],[v]]
B = [[1],[1]]
E = 0.01

for i in range(100):
    Ji = createMatrix(2,2,0)
    Jin,Jim = getDimensions(Ji)
    for k in range(Jin):
        for j in range(Jim):
            Ji[k][j] = J[k][j](B[0][0],B[1][0])
    print(Ji)
    Jinv = getMatrizInversa(Ji)
    print(Jinv)
    Fi = createMatrix(2,1,0)
    for k in range(2):
        Fi[k][0] = F[k][0](B[0][0],B[1][0])
    Bi = restaMatrix(B,multMatrix(Jinv,Fi))
    Be = restaMatrix(B,Bi)
    if abs(Be[0][0]) < E and abs(Be[1][0]):
        B = Bi
        break
    B = Bi

print("La solucion es",B)
print("u",u(B[0][0],B[1][0]))
print("v",v(B[0][0],B[1][0]))
```
