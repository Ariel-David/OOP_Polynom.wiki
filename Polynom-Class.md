# Functions:

`public Polynom()` -  Constructor - Zero (empty polynom). 
     
`public Polynom(String s)` - Constructor that get String.  
     
`private ArrayList<Monom> sortAndMerge(ArrayList<Monom> list)` - Sort function that sorting the Polynom by pow.  
     
`public double f(double x)` - function that calculate the Polynom according to x.  
      
`public void add(Polynom_able p1)` - Adding Polynom to another Polynom.   
        
`public void add(Monom m1)` - Adding Monom to Polynom.  
       
`public void substract(Polynom_able p1)` - Subtraction operation between 2 polynomials.   
         
`public void multiply(Polynom_able p1)` - Multiplication between 2 polynomials. 
         
`public boolean isZero()` - return true if the Polynom is empty.   

`public double root(double x0, double x1, double eps)` - calculate the root.

`public Polynom_able derivative()` - return the derivative of the Polynom.

`public double area(double x0, double x1, double eps)` - calculate the area.

`public void multiply(Monom m1)` - Multiplication between Polynom and Monom.

`public boolean equals(Object obj)` - check if the two Polynomials are equal according to f function between some range.








