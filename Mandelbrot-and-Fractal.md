# Mandelbrot set

The Mandelbrot set, named after its discoverer, the French mathematician Mandelbrot, is a fractal, an infinitely ramified mathematical object that contains structure within structure within structure, as deep as we care to look.
The definition of the Mandelbrot set is in terms of complex numbers as follows. Consider the equation

*z' = z<sup>2</sup> + c*

where _z_ is a complex number and _c_ is a complex constant. For any given value of _c_ this equation turns an input number z into an output number _z′_.

The definition of the Mandelbrot set involves the repeated iteration of this equation: we take an initial starting value of _z_ and feed it into the equation to get a new value _z′_.

Then we take that value and feed it in again to get another value, and so forth.

The Mandelbrot set is the set of points in the complex plane that satisfies the following definition:

_For a given complex value of _c_, start with _z_ = 0 and iterate repeatedly. If the magnitude |z| of the resulting value is ever greater than 2, then the point in the complex plane at position c is not in the Mandelbrot set, otherwise it is in the set._

In order to use this definition one would, in principle, have to iterate infinitely many times to prove that a point is in the Mandelbrot set, since a point is in the set only if the iteration never passes |z| = 2 ever. In practice, however, one usually just performs some large number of iterations, say 100, and if |z| hasn’t exceeded 2 by that point then we call that good enough.

## Task

Write a program to make an image of the Mandelbrot set by performing the iteration for all values of _c = x + iy_ on an _N x N_ grid spanning the region where −2 ≤ x ≤ 2 and −2 ≤ y ≤ 2. Make a density plot in which grid points inside the Mandelbrot set are colored black and those outside are colored white.
Hint: You will probably find it useful to start off with quite a coarse grid, i.e., with a small value (perhaps _N_ = 100) —so that your program runs quickly while you are testing it. Once you are sure it is working correctly, increase the value of N to produce a final high-quality image of the shape of the set.

```python
import matplotlib.pyplot as plt
from numpy import linspace,absolute


a1,b1,points1 = -2,0.5,100  # Side of x
a2,b2,points2 = -1,1,100    # Side of y
N_iter = 50                 # the maximum number of iterations


x_set = linspace(a1,b1,points1)
y_set = linspace(a2,b2,points2)


# Make an array to store the grids
mandset = zeros([points1,points2],float)

# Calculate the values in the array
for i in range(len(y_set)): 
    for j in range(len(x_set)):
        
        #initial conditions
        z = 0        
        c = x_set[j] + y_set[i]*1j       
        inset = True

        #we need to iterate it to see if the point satisfies the condition
        for k in range(N_iter):
            z = z**2+c
            #print('values:  ', k,z,c)
            if absolute(z)>2:
                inset = False
                break
        if inset:
            mandset[i,j] = 1
            
# Make the plot
plt.imshow(mandset,origin="lower",extent=[a1,b1,a2,b2])
plt.gray()
plt.show()
#plt.savefig('mandelbrot.pdf',format='pdf')
```
![Mandelbrot set](https://github.com/qzhu2017/2017-cmp/blob/master/img/mandelbrot_set.png)
