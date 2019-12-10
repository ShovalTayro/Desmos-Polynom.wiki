This project give you the option to do mathematical operations  on complex function for example :
void plus(function f1) - Add to this complex_function the f1 complex_function.
Example :  f(x)= plus(-1.0x^4+2.4x^2+3.1 , 0.1x^5-1.2999999999999998x+5.0)
void mul(function f1)-Multiply this complex_function with the f1 complex_function.
Example :  f(x)= mul(plus(-1.0x^4+2.4x^2+3.1 , 0.1x^5-1.2999999999999998x+5.0) , -1.0x^4+2.4x^2+3.1)
void div(function f1)- Divides this complex_function with the f1 complex_function. 
void max(function f1) - Computes the maximum over this complex_function and the f1 complex_function in a specific value x.
void min(function f1) - Computes the minimum over this complex_function and the f1 complex_function in a specific value x 
void comp(function f1) -This method wrap the f1 complex_function with this function: this.f(f1(x))	 
double f(double x) – computes the complex function in a given 'x' in the following way : compute the left side , right side and than do the operation between them.
For example : 
The value that given from th function  f(x)= div(plus(-1.0x^4+2.4x^2+3.1 , 0.1x^5-1.3x+5.0) , -1.0x^4+2.4x^2+3.1) at the point x =1 is : 1.82222222
function initFromString(String s) – returns a complex function from the form "operation (f1,f2)" from a given string . 
function initFromFile(String file) – Init a new collection of functions  from a given file.
void saveToFile(String file) – save a collection of complex function to"filename.txt".
<img width="1152" alt="שמירת בקובץ" src="https://user-images.githubusercontent.com/57803367/70504350-49deb880-1b2e-11ea-9ade-7e32d27e1872.png">

void drawFunctions(int width, int height, Range rx, Range ry, int resolution)- draw a function in a canvas that his size is the given width,height , in x&y range – max and min.using the  given resolution to draw points and put a line between them using stdDraw class.
For example :
for the function f(x)= div(plus(-1.0x^4+2.4x^2+3.1 , 0.1x^5-1.2999999999999998x+5.0) , -1.0x^4+2.4x^2+3.1) , and the given parameters weight=1000, height=600, resolution=500 , Range rx = new Range(-10,10) , Range ry = new Range(-5,15);
the function that draw is :
<img width="756" alt="פונקציה" src="https://user-images.githubusercontent.com/57350330/70455742-7c000400-1ab5-11ea-98ac-a9bec52b77e6.png">

void drawFunctions(String json_file) – read from the given file the width , height , range x&y , resolution , and draw the function using the method above. 
for example:
<img width="1152" alt="ציור מקובץ" src="https://user-images.githubusercontent.com/57803367/70504448-7e527480-1b2e-11ea-8bf0-378b2b0984c5.png">

String toString() – returns the complex_function in a String.

Boolean equals(Object obj) – check if our complex-function and the given object are equals or not. 
It is hard to define whether two complex function are really equals or not.
 You can have one function without operation and the other with operation and they are equals,  for example : cf1=x^2 , cf2 = mul(x,x)
You can also have complex function with the operations mul/plus/max/min. in this operation it really doesn’t matter which function is left or right , for example :cf1 = plus(x^3+2x^2 , 15x+8) , cf2 = plus(15x+8 , x^3+2x^2).
Another example for two different functions that are equals is two function that represent the same function but different in the way they wrote , cf1= div(x^2-1, x-1) , cf2= x+1. Cf1=cf2.
Because of all the examples above and more problems we understood that  it is really hard to define whether two com[plex function are  equals or not , so we offer "visual equals" .
In "Visual equals" we check if two complex function have the same f(x) for every x between (-10, 10)in steps of 0.1/
In this way we make sure that the function are equals in a vision way so if you draw them they will be the same in the range-x (-10,10).
