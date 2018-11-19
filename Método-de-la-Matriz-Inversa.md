# Método de la Matriz Inversa

Se puede obtener la solución a un sistema de ecuaciones al multiplicar una matriz por su inversa. La cual siempre tiene una matriz de identidad. La cual se obtiene con una serie de pasos.

**A^-1=1/|A|**

**|A|=Σ (-1)^i+j aij Dij**
```
def createMatriz(m,n,v):

   C = []

   for i in range(m):

       C.append([])

       for j in range(n):

           C[i].append(v)

   return C
```
 Esta función crea una matriz con dimensiones _m_, _n_ inicializados en el valor _v_.
```
def getDimensiones(A):

   return(len(A), len(A[0]))
```
Esta función obtiene las dimensiones de la matriz.
```
def sumMatrices(A,B):

   Am,An = getDimensiones(A)

   Bm,Bn = getDimensiones(B)

   if Am != Bm or An!= Bn:

       print("Las dimensiones son diferentes")

       return[]

   C = createMatriz(Am,An,0)

   for i in range(Am):

       for j in range(An):

           C[i][j] = A[i][j] + B[i][j]

   return C
```
Esta función obtiene una suma de matrices.
```
def mulMatrices(A,B):

   Am,An = getDimensiones(A)

   Bm,Bn = getDimensiones(B)

   if An != Bm:

       print("Las matrices no son conformables")

       return []

   C = createMatriz(Am,Bn,0)

   for i in range(Am):

       for j in range(Bn):

           for k in range(An):

               C[i][j] += A[i][k] * B[k][j]

   return C
```
Esta función obtiene la multiplicación de las matrices multiplicando una fila por otra y sumando los resultados.
```
def getMenorMatriz(A,r,c):

   m,n = getDimensiones(A)

   C = createMatriz(m-1,n-1,0)

   for i in range (m):

       if i == r:

           continue

       for j in range(n):

           if j == c:

               continue

           Ci = i

           if i > r:

                  Ci = i-1

           Cj = j

           if j > c:

               Cj = j-1

           C[Ci][Cj] = A[i][j]
   return C
```
 
```
def detMatriz(A):

   m,n = getDimensiones(A)

   if m != n:

       print("La matriz no es cuadrada")

       return -1

   if m == 1:

       return m

   if m == 2:

       return A[0][0]*A[1][1] - A[0][1]*A[1][0]

   det = 0

   for j in range(n):

       det += (-1)**(j)*A[0][j]*detMatriz(getMenorMatriz(A,0,j))

   return det
```
Esta función regresa el determinante de la matriz
```
def getMatrizAdyacente(A):

   m,n = getDimensiones(A)

   C = createMatriz(m,n,0)

   for i in range(m):

       for j in range(n):

           C[i][j] = (-1)**(i+j)*detMatriz(getMenorMatriz(A,i,j))

   return C
```
Esta función obtiene la matriz adyacente.
```
def getMatrizTranspuesta(A):

   m,n = getDimensiones(A)

   C = createMatriz(n,m,0)

   for i in range(m):

       for j in range(n):

           C[j][i] = A[i][j]

   return C
```
Esta función obtiene la matriz transpuesta.
```
def getMatrizInversa(A):

   detA = detMatriz(A)

   if detA == 0:

       print("La matriz no tiene inversa")

       return 0

   At = getMatrizTranspuesta(A)

   adyAt = getMatrizAdyacente(At)

   m,n = getDimensiones(A)

   C = createMatriz(m,n,0)

   for i in range(m):

       for j in range(n):

           C[i][j] = (1/detA)*adyAt[i][j]

   return C
```
Esta función obtiene la matriz inversa.
```
A = createMatriz(3,3,0)

A[0] = [4,1,-1]

A[1] = [2,5,2]

A[2] = [1,2,4]

 

C = createMatriz(3,1,0)

C[0] = [0]

C[1] = [3]

C[2] = [11]


invA = getMatrizInversa(A)

print(invA)

B = mulMatrices(invA, C)

print(B)
```
Para obtener los resultados simplemente se multiplica la matriz con los resultados con la matriz inversa.
```
[[0.2711864406779661, -0.1016949152542373, 0.11864406779661017], [-0.1016949152542373, 0.288135593220339, -0.1694915254237288], [-0.01694915254237288, -0.11864406779661017, 0.3050847457627119]]
[[1.0], [-0.9999999999999999], [3.0000000000000004]]
```