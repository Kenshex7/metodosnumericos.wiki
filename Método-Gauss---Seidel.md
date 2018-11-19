# Método Gauss - Seidel

El método es muy simple, se despeja cada _x_ en el sistema de ecuaciones. y se va sustituyendo en la x siguiente hasta encontrar un valor que tenga un error aceptable.
```
def getx1(x2,x3):
    return (210-20*x2-5*x3)/15
```
```
def getx2(x1,x3):
    return (-2*x1+x3)/3
```
```
def getx3(x1,x2):
    return x1/2
``` 
```
x1=0
x2=0
x3=0
error=0.01
x1a=0.00001
x2a=0.00001
x3a=0.00001
for i in range(5):
    x1=getx1(x2,x3)
    x2=getx2(x1,x3)
    x3=getx3(x1,x2)
    print("Itera: %d"%i,x1,x2,x3)
    ex1=abs((x1a-x1)/x1a)
    ex2=abs((x2a-x2)/x2a)
    ex3=abs((x3a-x3)/x3a)
    if(ex1<error and ex2<error and ex3<error):
        break
    x1a=x1
    x2a=x2
    x3a=x3
print("Los valores son: ")
print(x1,x2,x3)
print("El error es:")
print(ex1,ex2,ex3)
```
```
Itera: 0 14.0 -9.333333333333334 7.0
Itera: 1 24.11111111111111 -13.74074074074074 12.055555555555555
Itera: 2 28.30246913580247 -14.849794238683126 14.151234567901234
Itera: 3 29.082647462277087 -14.671353452217646 14.541323731138544
Itera: 4 28.714696692577345 -14.296023218005383 14.357348346288672
Los valores son: 
28.714696692577345 -14.296023218005383 14.357348346288672
El error es:
0.012651900765809205 0.02558252280095745 0.012651900765809205
```