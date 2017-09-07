# Mandelbrot set

The Mandelbrot set, named after its discoverer, the French mathematician Mandelbrot, is a fractal, an infinitely ramified mathematical object that contains structure within structure within structure, as deep as we care to look.
The definition of the Mandelbrot set is in terms of complex numbers as follows. Consider the equation

$$ z′ = z2 + c $$

where $z$ is a complex number and $c$ is a complex constant. For any given value of $c$ this equation turns an input number z into an output number $z′$.

The definition of the Mandelbrot set involves the repeated iteration of this equation: we take an initial starting value of $z$ and feed it into the equation to get a new value $z′$.

Then we take that value and feed it in again to get another value, and so forth.

The Mandelbrot set is the set of points in the complex plane that satisfies the following definition:
For a given complex value of c, start with z = 0 and iterate repeatedly. If the magnitude |z| of the resulting value is ever greater than 2, then the point in the complex plane at position c is not in the Mandelbrot set, otherwise it is in the set.

In order to use this definition one would, in principle, have to iterate infinitely many times to prove that a point is in the Mandelbrot set, since a point is in the set only if the iteration never passes |z| = 2 ever. In practice, however, one usually just performs some large number of iterations, say 100, and if |z| hasn’t exceeded 2 by that point then we call that good enough.

## Task

Write a program to make an image of the Mandelbrot set by performing the iteration for all values of $c = x + iy$ on an $N \times N$ grid spanning the region where −2 ≤ x ≤ 2 and −2 ≤ y ≤ 2. Make a density plot in which grid points inside the Mandelbrot set are colored black and those outside are colored white.
Hint: You will probably find it useful to start off with quite a coarse grid, i.e., with a small value (perhaps $N$ = 100) —so that your program runs quickly while you are testing it. Once you are sure it is working correctly, increase the value of N to produce a final high-quality image of the shape of the set.