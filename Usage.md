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