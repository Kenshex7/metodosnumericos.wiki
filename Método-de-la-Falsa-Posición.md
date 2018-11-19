# Método de la Falsa Posición

Al igual que el método de bisección se aproxima a la raíz el método de la falsa posición hace exactamente lo mismo, sólo que utiliza la formula:

**Xr=x0-(fx0/f'x0)**

Para hacer aproximaciones más rapidas a un error aceptable en la raíz.

```
def f(x):
    return x**4-8.6*x**3-35.51*x**2+464*x-998.46
```
```
def fprima(x):
    return 4*x**3-25.8**2-71.02*x+464
```
```
x0=7
itera=0
for i in range(100):
    itera+=1
    xr=x0-f(x0)/fprima(x0)
    fxr=f(xr)
    if abs(fxr)<0.0001:
        break
    x0=xr
```
```
print("El valor de la raiz es %0.5f"%x0)
print("Numero de iteraciones: %i"%itera)
```
```
El valor de la raiz es 7.36972
Numero de iteraciones: 76
```

Método de la Secante

Es igual pero la formula es la de abajo, que sirve para no tener que derivar

xr=x0-((fx0(x1-x0))/(fx1-fx0))