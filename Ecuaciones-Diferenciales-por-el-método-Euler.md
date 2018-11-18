# Ecuaciones Diferenciales por el método Euler

# EDO dx/dy=e**x condiciones iniciales y(0)=1

```
n=5
a=0
b=5 # propuesto
h=abs(a-b)/(n-1)
x=np.linspace(a,b,n)
y0=1
```
Aquí _h_ es la longitud de cada paso para llegar del valor inicial _a_ al valor siguiente _b_.

**h=(a-b)/n**

Y _x_ serán valores desde _a_ a _b_ con _n_ puntos, tal como dice una de las ecucaciones de Euler.

**Xn+1=Xn+h**

```
def fprima(x,y):
    return math.exp(x)

def euler(h,x,y0):
    y=[]
    y.append(y0)
    for i in range(1,len(x)):
        y.append(y[i-1]+h*fprima(x[i-1],y[i-1]))
    return y

```
La función _fprima_ devuelve la derivada de la función original.
La función euler regresa un arreglo con los puntos siguientes de _y_ tomando el valor anterior mas _h_ por _fprima_ de los valores anteriores, tal como dice la ecuación de Euler.

**Yn+1=Yn+h*f(Xn,Yn)**

```
y=euler(h,x,y0)
print(y)

plt.plot(x,y)
plt.plot(x,[math.exp(xi)for xi in x],'r')
```
En la función principal sacamos _y_ de _x_ con la formula de Euler y después la ponemos en una gráfica.
```
[1, 2.25, 6.612928696827302, 21.841046147706642, 74.99239864778512]
```
![Euler](https://raw.githubusercontent.com/Kenshex7/metodosnumericos/master/Euler.PNG)

En la imagen se aprecia que la grafica sacada del método de euler (en azul), se aproxima a la gráfica real (en rojo).