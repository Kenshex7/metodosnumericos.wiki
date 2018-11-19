# Método de la Falsa Posición

Al igual que el método de bisección se aproxima a la raíz el método de la falsa posición hace exactamente lo mismo, sólo que utiliza la formula:

**Xr=x0-(fx0/f'x0)**

Para hacer aproximaciones más rapidas a un error aceptable en la raíz.

```
#Elegir valores iniciales x0 y x1
#Donde haya un cambio de signo
xarray=np.linspace(10,25,100)
yarray=np.zeros(100)
for i in range(100):
    yarray[i]=fun(xarray[i])
plt.plot(xarray,yarray)
plt.grid()

x0=0.5
x1=2.5
for i in range(10):
    f0=fun(x0)
    f1=fun(x1)
    if(f0*f1>0):
        print("no hay raíz en este rango")
        break
    x=x1-(f0*(x1-x0)/f1-f0)
    fx=fun(x)
    if(fx*f1<0):
        x0=x
    else:
        x1=x
    if abs(fx)<0.01:
        break
print("la raiz es %.5f"%x0)
```
![Falsa posición](https://raw.githubusercontent.com/Kenshex7/metodosnumericos/master/Biseccion.PNG)