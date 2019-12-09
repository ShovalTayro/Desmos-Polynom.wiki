Monom/Polynom derivative()- this method returns the derivative of  every Monom from the Polynom/ the Monom ax^b. returns b*ax^b-1.
double f(double x) - this method returns the value of the Monom/Polynom in index x.
void add(Monom m)- This method add between two Monomies. if they have the same power, else throw error.
void multiply(Monom d) - This method multiply between two Monomies.
for example : 
Monom m1 = 1.0x^2 , Monom m2 = -1.0x^3
1.0x^2 * -1.0x^3 = -1.0x^5

String toString()- returns the Monom as a String "ax^b"
void add(Polynom_able p1)- this method add between two Polynomials.
if "this Polynom" doesn't have one of the Monomials power from p1 we add this Monom to "this Polynom" , else add the coefficent.
for example : 
Polynom p1 = -1.0x^3-3.0 ,  Polynom p2 = 1.0x^4-5.0x^3+3.0x^2-1.0x+1.0
-1.0x^3-3.0 + 1.0x^4-5.0x^3+3.0x^2-1.0x+1.0 = 1.0x^4-6.0x^3+3.0x^2-1.0x-2.0

void substract(Polynom_able p1) - This method substract between two Polynomials.
void multiply(Polynom_able p1)- This method multiply "this Polynom" && p1
we multiply every Monom in p1 with every Monom from "this Polynom" using the method of multiple Monom m1 with Monom m2.
for example : 
Polynom p1 = 2.0x^7+3.0x+6.0 ,  Polynom p2 = -1.0x^3-4.0x-0.5
2.0x^7+3.0x+6.0 * -1.0x^3-4.0x-0.5 = -2.0x^10-8.0x^8-1.0x^7-3.0x^4-6.0x^3-12.0x^2-25.5x-3.0

Double root(double x0, double x1, double eps) – this method returns us the index 'x' , that f(x)<=epsilon.
double area(double x0, double x1, double eps)- this method returns us the area between the polynom and  the x axis ,using Riemann's Integral : https://en.wikipedia.org/wiki/Riemann_integral.
for example : 
The area of Polynom p1=2.0x+1.0, between 0 to 2 is: 5.999799999999623

for more info about Monom&Polynom methods you can read in this link:  
https://github.com/ShovalTayro/Ex0/blob/master/README.md.