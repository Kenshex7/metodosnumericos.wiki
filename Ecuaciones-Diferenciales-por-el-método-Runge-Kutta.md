# Ecuaciones Diferenciales por el método Runge-Kutta

Se utiliza para encontrar solución a ecuaciones diferenciales donde se utiliza un valor inicial de y para llegar a un valor siguiente de _y_.

Ejemplo

y'-xy=0; y(0)=1; y(2)=?
h=0.5; h=0.25
```
x0=0
y0=1
xn=2
h=0.5
f=lambda x,y:x*y
n=int(abs(x0-xn)/h)+1
x=np.linspace(x0,xn,n)
```
_n_ es el tamaño del paso en _x_
```
def rk1(y0,h,f,x):
    y=[]
    y.append(y0)
    for i in range(1,len(x)):
        y.append(y[i-1]+h*f(x[i-1],y[i-1]))
    return y
```
_rk1_ es para sacar _k1_ el cual es una aproximación poco acertada.
```
def rk2(y0,h,f,x):
    y=[]
    y.append(y0)
    for i in range(1,len(x)):
        k1=h*f(x[i-1],y[i-1])
        k2=h*f(x[i-1]+h/2,y[i-1]+k1/2)
        y.append(y[i-1]+h*f(x[i-1],y[i-1]))
    return y
```
_rk2_ es una aproximación más cercana que utiliza medio paso y _k1_ para ser más exacta.
```
def rk3(y0,h,f,x):
    y=[]
    y.append(y0)
    for i in range(1,len(x)):
        k1=h*f(x[i-1],y[i-1])
        k2=h*f(x[i-1]+h/2,y[i-1]+k1/2)
        k3=h*f(x[i-1]+h/2,y[i-1]+k2/2)
        y.append(y[i-1]+h*f(x[i-1],y[i-1]))
    return y
```
De la misma manera _rk3_ utiliza _k2_ y el mismo medio paso .
```
def rk4(y0,h,f,x):
    y=[]
    y.append(y0)
    for i in range(1,len(x)):
        k1=h*f(x[i-1],y[i-1])
        k2=h*f(x[i-1]+h/2,y[i-1]+k1/2)
        k3=h*f(x[i-1]+h/2,y[i-1]+k2/2)
        k4=h*f(x[i-1]+h/2,y[i-1]+k3)
        y.append(y[i-1]+1/6*(k1+2*k2+2*k3+k4))
    return y
```
_rk4_ utiliza de la misma manera un medio paso y la _k_ anterior. 

Finalmente se utiliza la formula de Runge-Kutta de cuarto orden para sacar las _y_'s y graficar. 
```
plt.plot(x,rk1(y0,h,f,x),'r')
plt.plot(x,rk2(y0,h,f,x),'b')
plt.plot(x,rk4(y0,h,f,x),'y')
plt.plot(x,[exp(xi**2/2) for xi in x],'p')
```
![Runge-Kutta](https://raw.githubusercontent.com/Kenshex7/metodosnumericos/master/Runge-Kutta.PNG)