# Método de bisección

Dado un rango inicial donde haya cambio de signo, dividir el rango por mitad hasta encontrar la raíz.

```
def fun(x):
    return 1-(((400)*(3+x))/((9.81)*(3*x+(x**2)/2)**3))
```
La función _fun_ es el valor de la función que vamos a encontrar las raíces. 
```
#Elegir valores iniciales x0 y x1
#Donde haya un cambio de signo
xarray=np.linspace(10,25,100)
yarray=np.zeros(100)
for i in range(100):
    yarray[i]=fun(xarray[i])
plt.plot(xarray,yarray)
plt.grid()
```
Primero graficamos la función _fun_ y elegimos valores iniciales de _x0_ y _x1_ donde haya cambio de signo
![Biseccion](https://raw.githubusercontent.com/Kenshex7/metodosnumericos/master/Biseccion.PNG)
```
x0=0.5
x1=2.5
for i in range(10):
    f0=fun(x0)
    f1=fun(x1)
    if(f0*f1>0):
        print("no hay raíz en este rango")
        break
    x=(x0+x1)/2
    fx=fun(x)
    if(fx*f1<0):
        x0=x
    else:
        x1=x
    if abs(fx)<0.01:
        break
```
Después evaluamos en los valores iniciales la función _fun_ y si no son raíces verificamos si es mayor que 0, si no lo es, utilizamos la función **x=(x0+x1/2)** para encontrar un punto intermedio. Evaluamos con la función _fun_ y si el valor es mayor o menor se cambia _x1_ o _x2_ por el valor de _x_ para irse acercando cada vez más a la raíz.
```
print("la raiz es %.5f"%x0)
la raiz es 1.50000
```