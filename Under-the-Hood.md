# Under the Hood
## Objects
The fundamental object is a Chebyshev polynomial. An object has three private properties:
* coeff: The coefficient multiplying the polynomial.  Only Chebyshev polynomials of degree 0 can have this property set to anything other than 1. Why this is shall be explained later in this section.
* degree: The degree of the polynomial.  For example, the degree of T_3(x) is 3.
* symbol: The variable of the polynomial. The independent variable of the polynomial is set when the object is instantiated.

## Sums and products
Sums and products of Chebyshev polynomials are represented as a single matrix. Each column of the matrix represents a product of polynomials, and each row represents a sum. The row has primacy over the column, so a matrix represents a sum of products. 

As noted earlier, only Chebyshev polynomials of degree 0 can have coefficients whose values are other than 1. This was done to accommodate the matrix structure of sums since all entries of the matrix must be Chebyshev objects, even the term is simply a number. Consequently, all numbers are treated as Chebyshev polynomials of degree 0 since T_0(x) = 1. For example, the polynomial

T_3(x) + 2*T_2(x) + 3*T_1(x) + 4

would be represented by a 2-by-4 matrix. In the case that only some of the terms have a coefficient different than 1, all other terms are multiplied by T_0 with a coefficient of 1.

## horzcat
Sums are represented as by a column in a matrix so addition is accomplished by horizontal concatenation of matrices. Of course, some care must be taken to ensure that all column vectors being concatenated are of the same length. Such a situation would arise when products of Chebyshev polynomials are added to single Chebyshev polynomials or to products with fewer terms. In such a case, the products with fewer terms is padded with factors of T_0 to make the column vector lengths equal. When T_0 is used for padding or to represent a number, the symbol is set to the letter 'A', which is reserved for this purpose.

## simplify
The simplify method utilizes the recurrence relation

![](http://mathurl.com/l4xbshu.png)

recursively to reduce a product of two Chebyshev polynomials of the same symbol to a sum of single Chebyshev polynomials.

Terms in a sum are parsed out and treated individually. If there are more than two terms in the product, it must be decided from which end application of the recurrence relation will proceed. To this end, a binary tree of the product is constructed using the ```tree``` method. Columns of the matrix produced by ```tree``` are used as inputs to the ```mask``` method which picks out two Chebyshev objects to process. The output of the ```simp``` method, which simply applies the recurrence relation to two Chebyshev objects, is multiplied by the remaining terms in the product, and then moves on to the next term in the sum. Each pass reduces the number of Chebyshev polynomials in the product by one until the sum consists only of single Chebyshev polynomials. 

## combine (private)
The private method combine identifies and combines like terms in a sum. It can identify terms consisting of a product of several Chebyshev polynomials of different variables.

Like terms are identified by a hash function. First, a hash is computed for each term in the sum. The hash is the product of the bitwise xor of the ASCII value of the symbol and the degree. If the term is a product of polynomials, then the hash is the product of the hashes of each Chebyshev polynomial in the product. 

Because multiplication is in this case commutative, it is important that the hash is independent of the order of the Chebyshev polynomials in the product. xor was chosen as the operation to ensure that the hash for a given variable-degree combination is unique. Moreover, since the hash only takes symbol and degree into account, terms with coefficients will have the same hash as those without coefficients which is . For example, the hashes for the terms in the sum
```
T_2(x)*T_3(x) + T_3(x)*T_4(x) + T_2(x)*T_4(x) + 2*T_2(x)*T_4(x)
```
are
```
975390
991380
983320
983320
```
Then the list of hashes is used to combine like terms by identifying terms in the sum with equal hashes. The coefficients of those terms are added and a new Chebyshev object is constructed for each unique term in the sum.

## sort (private)
The overloaded sort method sorts Chebyshev objects by their symbols.

## mask (private)
The private mask method produces sub-products according to the given mask vector. For example, 
```
>> E
ans = T_2(x)*T_3(x)*T_4(x)*T_5(x)
>> E.mask([0 1 0 1])
ans = 
T_3(x)*T_5(x)
```

## tree (private)
The private tree method constructs a binary tree from a product of Chebyshev objects of like symbol. It does so by first sorting the product in order to group all Chebyshev objects of the same symbol. The binary tree is represented by a matrix in which the row indicates a term in the product. Working from left to right (or up the tree), the non-zero entries in a column indicate which terms are simplified. For example, there tree associated with the product

T_2(x)*T_3(x)*T_4(x)

is

```
ans = 
      
    1    0    0    0
    1    0    0    0   
    0    1    0    0
```

which with the help of the ```mask``` method leads to the order of operations

```
simplify(T_4(x)*simplify(T_2(x)*T_3(x)))
```
