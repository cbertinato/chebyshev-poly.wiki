# Usage

## Object instantiation
A Chebyshev object can be instantiated in three ways:

1.) By degree and variable:
```
>> A = Chebyshev(3,'x')
A =
T_3(x)
```
The dependent variable can be specified as either an alphabetic character or a symbol that has already been instantiated with the ```syms``` keyword.

2.) Using another Chebyshev object:
```
>> B = Chebyshev(A)
B =
T_3(x)
```
This method is in effect a copy of the first object.

3.) As a sum of Chebyshev polynomials in descending degree with coefficients in one variable, much like the ```poly()``` function for regular polynomials:
```
>> C = Chebyshev([1 2 3 4], 'x')
C =
T_3(x) + 2*T_2(x) + 3*T_1(x) + 4
```

## Methods
### Addition and multiplication
```
>> A + D
ans = 
T_3(x) + T_2(y)
>> A*D
ans =
T_3(x)*T_2(y)
```
Products are sorted so that Chebyshev objects of like dependent variable are grouped together.

### Simplification
The ```simplify``` method utilizes the relation

![](http://mathurl.com/l4xbshu.png)

For example,
```
>> A*E
ans = 
T_3(x)*T_2(x)
>> simplify(A*E)
ans =
0.5*T_5(x) + 0.5*T_1(x)
```

### Differentiation
The ```diff``` method utilizes the relation

![](http://mathurl.com/lzyeuqy.png)

For example,
```
>> A
ans =
T_3(x)
>> diff(A,'x')
ans =
6*T_1(x) + 6*T_3(x) + 6*T_5(x)
```

The ```diff``` method will apply the product rule when differentiating products of Chebyshev polynomials:

```
>> C
ans =
T_2(x)*T_3(x)
>> diff(C,'x')
ans =
4*T_1(x)*T_3(x) + 4*T_3(x)*T_3(x) + 6*T_1(x)*T_2(x) + 6*T_3(x)*T_2(x) + 6*T_5(x)*T_2(x)
```

### Generating the polynomial form
The ```sympoly``` method utilizes the recurrence relation

![](http://mathurl.com/mu8tsz8.png)

to construct the polynomial form for the given Chebyshev object.  For example,

```
>> A
ans = T_3(x)
>> sympoly(A)
ans =
4*x^3 - 3*x
```

```sympoly``` works with polynomials of mixed variables as well, as shown in the following example,

```
>> C
ans = 
T_2(x)*T_3(y)
>> sympoly(C)
ans =
8*x^2*y^3 - 6*x^2*y - 4*y^3 + 3*y
```