# Método de convergencia

Convergencia la diferencia entre los valores actuales y anteriores tienden a cero. Divergencia los valores varían.

```
def xnew(xprev):
    return (2*xprev**2 + 3)/5
```
 
```
import matplotlib.pyplot as plt
#Ejemplo convergencia
X0=0
iteraciones=1
X1=0
X0array=[]
X1array=[]
for i in range (100):
    X1 = xnew(X0)
    X0array.append(X0)
    X1array.append(X1)
    if abs(X1 - X0)<0.000001:
        break
    X0=X1
    iteraciones+=1
print("La raiz es %.5f" %X1)
print("Numero de iteraciones %d"%iteraciones)
```
```
plt.plot(X0array,X1array)
plt.grid()
La raiz es 1.00000
Numero de iteraciones 50`
```