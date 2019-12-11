![](https://github.com/AmirHoshen/Polynom/blob/master/Project_PolynomIMG.png)
Welcome to the Polynom wiki!
### authors: Amir Hoshen & Peleg Zoborovsky



## About:
contains:
ComplexFunction\Polynom\Monom\GUI

Using Monom Polynom and ComplexFunctions from this project with the use of GUI, resulting in a drawing of the result of a written file or by default if a given file is not readable. 
this Project contains various classes (Explained below):

Monom objects and a few of the methods to manipulate this kind of monom's.
Polynom objects and a few of the methods to manipulate this kind of Polynom's.
ComplexFunction objects and a few of the methods to manipulate this kind of ComplexFunction's combining both of Monom's and Polynom's objects.

## Monom main Functionality:
***
### equals(Object Obj):
the method will check between 2 Monom's if they are identical return true
otherwise, return false.

### get_Coefficient,get_Power:
return the value of the Monom coefficient and degree.

### public Monom(double a, int b):
Monom constructor, given two parameters from the shape ax^b 
a is the Coefficient and b is the Monom degree.

### public Monom(Monom ot):
Monom copy constructor 

### public Monom(String str):
The method will initiate Monom from a given String after
Compering this String str to a REGX <e.g in code>.
 
### public boolean errorDetector(String s):
the method checks for illegal input inserted in this given string
e.g if the '-', '.', '^' or the '*'  sign appeared in this string more than once.

### public double f(double x):
compute the Monom value at x point.

### public Monom derivative():
compute the Monom direvative.
  
### public boolean isZero():
check for 0's at the Monom coefficient return true if it is, false otherwise.

### public void add(Monom m):
adding one Monom to another if and only if they're at the same degree.

### public Monom substract(Monom m):
substract one Monom from another.

### public void multiply(Monom d):
multiplying one Monom with the other.
if one of their coefficients is 0 then this is a zeroMonom.

### public String toString():
printing Monom object from the shape:
a'x', '0' or a'*x'b
where a is the coefficient and b is the power.


## Polynom main Functionality:
***
this class has an ArrayList<type Monom> resulting a Polynom from the shape:
a1X^b1+ a2X^b2+ ....+a(N)X^b(N).

### getPoly():
 will return this Polynom.

### setPoly(ArrayList<Monom> Poly):
generate a Polynom equals to given ArrayList Poly.

### public Polynom():
default constructor for Polynom initializing ArrayList of 0's.

### public Polynom(Polynom p):
copy constructor for Polynom given another one.
using an iterator type Monom for every single element
(each element in Polynom List defined as Monom) in this list.

### public Polynom(Monom m):
copy constructor for Polynom object that gets a Monom type to copy from.

### public Polynom(String str):
generating a Polynom from a given String,
replacing first all spaces '" "' with '"' and lower case the 'x' chars in the given string.
this method also contains a REGX looking for the correct Polynom shape,
in case everything went well sorting this Polynom where the highest degree Monom is first.
the method throws an exception in case of illegal input.

### public double f(double x):
compute the value of this Polynom in x point.
using iterator type Monom for each element from the Polynom list.

### public void add(Polynom_able p1):
the method adding a Polynom to this Polynom removing 0's caused by substract e.g(-x+x).

### public void add(Monom m1):
adding a Monom to this Polynom then sorting the Polynom, removing all 0's from Polynom.

### public void substract(Polynom_able p1):
substract Polynom p1 from this Polynom, removing 0's from Polynom.

### public void multiply(Polynom_able p1):
multiplying this polynom with p1 polynom using an iterator on all polynom variables
using temporary Monom's for calculation in order to undamaged the Polynom in each iteration, the answer will be put at this(class) polynom after calculation.

### public boolean equals(Polynom_able p1):
check if both Polynom's are equals.

### public void zeroCorrection():
removing '0' elements from the Polynom list using an iterator type Monom, then sorting Polynom.

### public boolean isZero():
this method returns true if this is a 0's Polynom, otherwise false.

### public double root(double x0, double x1, double eps):
Compute a value xTag (x0<=xTag<=x1) for with |f(xTag)| <eps
assuming (f(x0)*f(x1)<=0, else should throws runtimeException
computes f(xTag) such that:
(i) x0<=xTag<=x1 &&
(ii) |f(xTag)|<eps

### public Polynom_able copy():
copy constructor.

### public Polynom_able derivative():
the method will result in this polynom derivative into a new Polynom.

### public double area(double x0, double x1, double eps):
This function computes Riemann's Integral over this Polynom starting from x0, till x1 using epsilon(eps) size steps, We used:
https://en.wikipedia.org/wiki/Riemann_integral.

### public Iterator<Monom> iteretor():
iterator type monom for each element monom in this polynom list.

### public String toString():
printing the result Polynom using decimal format, maximum 2 numbers after the decimal point.


## ComplexFunction Functionality:

### public ComplexFunction():
creates an empty ComplexFunction with left and right being null and the operator assigned to Error
so it wouldn't work in any case unless modified to be functioning.
### public ComplexFunction(String op, function left, function right):
takes a string as operator input and if its a correct string it will assign the operator to it and create a left function
corresponding to the order it was inserted left function and right after.
### public ComplexFunction(Operation op, function left, function right):
takes the operator and assigns it to the operator of the ComplexFunction and assigns left function to the left of ComplexFunction and the right the same way to the right of ComplexFunction.  
### public ComplexFunction(function function):
Takes Function and builds a ComplexFunction according to the object type:
for a Monom would create a ComplexFunction with the none operator and the Monom to be the left function same for the Polynom and if its a ComplexFunction it copies the parameters to a new one.
### public static boolean isBalanced(String s):
checking with two stacks the number of '(' and ')' in a string and if there are unbalanced number of bracket it would return false and if in some point in the search there are more ')' than '(' so it would also return false otherwise true.
### public void plus(function f1):
creates new ComplexFunction if there is right function and assigns the old one to be the left function of the new one and adds the operator Plus to the new one corresponding to the function and if the right of the current ComplexFunction is null assigns Plus operator the the current one and the new function to be in the right. 
### public void mul(function f1):
creates new ComplexFunction if there is right function and assigns the old one to be the left function of the new one and adds the operator Times to the new one corresponding to the function and if the right of the current ComplexFunction is null assigns Times operator the the current one and the new function to be in the right. 
### public void div(function f1):
creates new ComplexFunction if there is right function and assigns the old one to be the left function of the new one and adds the operator Divid to the new one corresponding to the function and if the right of the current ComplexFunction is null assigns Divid operator the the current one and the new function to be in the right. 
### public void max(function f1):
creates new ComplexFunction if there is right function and assigns the old one to be the left function of the new one and adds the operator Max to the new one corresponding to the function and if the right of the current ComplexFunction is null assigns Max operator the the current one and the new function to be in the right. 
### public void min(function f1):
creates new ComplexFunction if there is right function and assigns the old one to be the left function of the new one and adds the operator Min to the new one corresponding to the function and if the right of the current ComplexFunction is null assigns Min operator the the current one and the new function to be in the right. 
### public void comp(function f1):
creates new ComplexFunction if there is right function and assigns the old one to be the left function of the new one and adds the operator Comp to the new one corresponding to the function and if the right of the current ComplexFunction is null assigns Comp operator the the current one and the new function to be in the right. 
### public function left():
returns the left function of ComplexFunction.
### public function right():
returns the right function of ComplexFunction.
### public Operation getOp():
returns the Operator function of ComplexFunction.
### public double f(double x):
returns a number according to the left and right functions recursively and if it's divide it would check if the rifht f(x)
doesn't return zero if it does it would throw ArithmeticException saying you can't preform the operation.
### public function initFromString(String s):
return a new ComplexFunction by using initFromString where it assumes the operator is the first thing the string contains
and looks for the first opening bracket and the comma of the corresponding bracket and recursively sends the inside of
the brackets to the same Function until it gets only Polynom looking string to end the recursion and returns the ComplexFunction that started it all.  
### public int commaFinder(String s):
commaFinder is looking for the comma that belongs to the first bracket we count the first bracket and each bracket after the first makes the comma after it invisible and only after it would get the closing bracket it would go back to keep looking for the comma of the first bracket using break to stop extra search and less operations.
### public function copy():
copies the current ComplexFunction
### public String toString():
Creates a String with each operation and the inner left and right String of the functions according to their toString() function if it a Polynom or Monom Would be using their own toString to create a string of the object.
### public String Operation(Operation operation):
Operation returns the string according to its relevant Case Example: if operation = Plus it would return the String "plus"
### public boolean equals(Object obj):
checks for equal objects of the same type may be plus(2x,x) == mul(3x,1) etc.
***
