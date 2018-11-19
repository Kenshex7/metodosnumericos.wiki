# Método Lagrange
En el método de lagrange se utiliza para interpolar con las formulas de Lagrange, las cuales consisten en:
**Pn(x)=sumatoria(fi*Productorio((x-xj)/(xi-xj)))**

```
x=[0,0.33,0.66,1]
y=[1,1.391,1.935,2.718]
pL=''
for k in range(len(x)):
    pL+=str(y[k])+'* ('
    Lxk=1
    for j in range(len(x)-1):
        if(k==j):
            continue
        pL+='(x-%f)*'%(x[j])
        Lxk*=x[k]-x[j]
    pL=pL[:-1]+'/%f)+'%(x[j])
pL=pL[:-1]
expr=sympify(pL)
print(expand(pL))
plt.plot(x,y,'ro')
x2=np.linspace(0,1,100)
y2=[]
x=symbols('x')
for i in range(len(x2)):
    y2.append(expr.subs(x,x2[i]))
plt.plot(x2,y2)
```
```
1.13 seconds
4.11818181818182*x**3 + 2.47754545454545*x**2 - 2.96156*x + 0.33
```
![Lagrange](https://raw.githubusercontent.com/Kenshex7/metodosnumericos/master/Lagrange.PNG)