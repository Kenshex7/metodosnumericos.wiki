# Método Punto fijo

```
def xnew(xprev):
    return (2*xprev**2 + 3)/5
```
 
```
X0=0
iteraciones=1
for i in range (100):
    X1 = xnew(X0)
    if abs(X1 - X0)<0.000001:
        break
    X0=X1
    iteraciones+=1
print("La raiz es %.5f" %X1)
print("Numero de iteraciones %d"%iteraciones)
La raiz es 1.00000
Numero de iteraciones 50
```
