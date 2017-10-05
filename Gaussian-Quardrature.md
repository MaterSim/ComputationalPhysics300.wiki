# Gaussian Quadrature

Gaussian Quadrature is a numerical integration method to approximate the definite integral of a function. The Gaussian Quadrature guarantees a precise calculation of integration of all polynomial up to degree of (2n-1) given a weighted sum of function values at n points within the domain of integration [-1,1].

An integral function can be expressed with the following general approximation:

![First Equation](https://latex.codecogs.com/gif.latex?%5Cint_%7Ba%7D%5E%7Bb%7D%20f%28x%29%20dx%3D%5Csum_%7Bi%3D1%7D%5E%7BN%7D%20f%28x_%7Bi%7D%29%20w_%7Bi%7D)

where ![](https://latex.codecogs.com/gif.latex?w_%7Bi%7D) is the corresponding weight for ![](https://latex.codecogs.com/gif.latex?f%28x_%7Bi%7D%29). In the case of the trapezoidal method the weights are (h/2, h/2) and (h/3, 4h/3, h/3) in the case of Simpson’s method. In addition, the points ![](https://latex.codecogs.com/gif.latex?x_%7Bi%7D) are separated equidistantly.
Gauss-Legendre integration is introduced in this section. However, a basic introduction of Legendre polynomial is required.

## Legendre Polynomial

Let’s consider an ordinary differential equation of this form:

![second equation](https://latex.codecogs.com/gif.latex?%5Cfrac%7Bd%7D%7Bdx%7D%20%5B%281-x%5E%7B2%7D%29%5Cfrac%7Bd%7D%7Bdx%7DP_%7Bl%7D%28x%29%5D&plus;l%28l&plus;1%29P_%7Bl%7D%28x%29)

where l∈![](https://latex.codecogs.com/gif.latex?%5Cmathbb%7BZ%7D). The equation (2) can be solved by the standard power series method. The equation is called Legendre’s differential equation.

The solution of Legendre’s differential equation is called Legendre polynomials:

![](http://upload.wikimedia.org/math/0/f/c/0fce63d577a570bcf997a4064b6eaa99.png)

In fact, these solutions are orthogonal polynomials which have the following property:

![](https://latex.codecogs.com/gif.latex?%5Cint_%7B-1%7D%5E%7B1%7DP_%7Bn%7D%28x%29P_%7Bm%7D%28x%29dx%3D%5Cfrac%7B2%7D%7B2m&plus;1%7D%5Cdelta_%7Bn%2Cm%7D)

## Gauss-Legendre Integration

Since we had introduced some property of Legendre polynomials (equation 3), we can talk about Gauss-Legendre integrations. As a starting point for our discussion, we will assume that the function f(x) can be approximated by a polynomial of order 2n-1, f(x)=P_(2n-1) (x) because the Gaussian Quadrature guarantees a precise calculation of integration of all polynomial up to degree of (2n-1). As described in equation 1, we can take the integral by substituting a and b to -1 and 1:

![](https://latex.codecogs.com/gif.latex?%5Cint_%7B-1%7D%5E%7B1%7D%20f%28x%29dx%3D%5Csum_%7Bi%3D1%7D%5E%7BN%7Df%28x_%7Bi%7D%29w_%7Bi%7D)

In other words, knowing the n abscissas ![](https://latex.codecogs.com/gif.latex?x_%7Bi%7D) and the corresponding weight values ![](https://latex.codecogs.com/gif.latex?w_%7Bi%7D) we can compute the integral. In the first step, let’s decompose ![](https://latex.codecogs.com/gif.latex?P_%7B2n-1%7D) (x) into two terms:

![](https://latex.codecogs.com/gif.latex?P_%7B2n-1%7D%28x%29%3DP_%7Bn-1%7D%28x%29P_%7Bn%7D%28x%29&plus;r_%7Bn-1%7D%28x%29)

where ![](https://latex.codecogs.com/gif.latex?P_%7Bn%7D) are Legendre polynomials of order n. ![](https://latex.codecogs.com/gif.latex?P_%7Bn-1%7D) and ![](https://latex.codecogs.com/gif.latex?r_%7Bn-1%7D) are polynomials of order (n-1). Let’s integrate both sides of equation 5:

![Sixth equation](https://latex.codecogs.com/gif.latex?%5Cint_%7B-1%7D%5E%7B1%7DP_%7B2n-1%7D%28x%29dx%3D%5Cint_%7B-1%7D%5E%7B1%7DP_%7Bn-1%7D%28x%29P_%7Bn%7D%28x%29dx&plus;%5Cint_%7B-1%7D%5E%7B1%7Dr_%7Bn-1%7D%28x%29dx)

Based on equation 3, we know that the first term of the right-hand side is zero because ![](https://latex.codecogs.com/gif.latex?P_%7Bn-1%7D) (x) is orthogonal to ![](https://latex.codecogs.com/gif.latex?P_%7Bn%7D) (x).
Apparently, Gauss know that ![](https://latex.codecogs.com/gif.latex?P_%7Bn%7D) (x) has n zeros in [-1,1], which we will label ![](https://latex.codecogs.com/gif.latex?g_%7B1%7D%2Cg_%7B2%7D%2Cg_%7B3%7D%2C%20...%2Cg_%7Bn%7D). For these points, we have the relation:

![](https://latex.codecogs.com/gif.latex?P_%7B2n-1%7D%28g_i%29%3Dr_%7Bn-1%7D%28g_i%29)

Expressing ![](https://latex.codecogs.com/gif.latex?r_%7Bn-1%7D%28x%29) (x) with Legendre polynomials:

![Eighth equation](https://latex.codecogs.com/gif.latex?r_%7Bn-1%7D%28x%29%3D%5Csum_%7Bk%3D1%7D%5E%7Bn-1%7DP_k%28x%29w_k)

Thus, we can express equation 7 in the form of equation 8:

![Ninth equation](https://latex.codecogs.com/gif.latex?P_%7B2n-1%7D%28g_i%29%3D%5Csum_%7Bk%3D0%7D%5E%7Bn-1%7DP_k%28g_i%29w_k)

Expressing equation 9 into matrix form:

![Tenth equation](https://latex.codecogs.com/gif.latex?P_%7B2n-1%7D%28x_1%2C%20...%2Cx_n%29%3D%5Cbegin%7Bpmatrix%7D%20P_0%28g_1%29%20%26%20...%20%26%20P_k%28g_1%29%5C%5C%20...%20%26%20...%20%26%20...%5C%5C%20P_0%28g_n%29%20%26%20...%20%26%20P_k%28g_n%29%20%5Cend%7Bpmatrix%7D%5Cbegin%7Bpmatrix%7D%20w_0%5C%5C%20...%20%5C%5C%20w_k%20%5Cend%7Bpmatrix%7D)

In order to solve for the ![](https://latex.codecogs.com/gif.latex?w_k), we need to invert the matrix ![](https://latex.codecogs.com/gif.latex?P_k%28g_i%29):

![Eleventh equation](https://latex.codecogs.com/gif.latex?w_k%3D%5Csum_%7Bi%3D0%7D%5E%7Bn%7DP_%7B2n-1%7D%28g_i%29P_%7Bik%7D%5E%7B-1%7D)

Finally, we can get back to our integral equation (4):

![Twelveth equation](https://latex.codecogs.com/gif.latex?%5Cint_%7B-1%7D%5E%7B1%7Df%28x%29dx%3D%5Cint_%7B-1%7D%5E%7B1%7DP_%7B2n-1%7D%28x%29dx%3D%5Csum_%7Bk%3D0%7D%5E%7Bn-1%7Dw_k%5Cint_%7B-1%7D%5E%7B1%7DP_k%28x%29dx)

Due to this Legendre polynomials are only defined in [-1,1], we can change our integration limits from [a,b] ![](https://latex.codecogs.com/gif.latex?%5Crightarrow) [-1,1] by the following substitution:

![Thirteenth equation](https://latex.codecogs.com/gif.latex?x%20%5Crightarrow%20%5Cfrac%7Bb-a%7D%7B2%7Dx&plus;%5Cfrac%7Bb&plus;a%7D%7B2%7D)

This transformation leads to:

![Fourteenth equation](https://latex.codecogs.com/gif.latex?%5Cint_%7Ba%7D%5E%7Bb%7Df%28x%29dx%5Crightarrow%20%5Cfrac%7Bb-a%7D%7B2%7D%5Cint_%7B-1%7D%5E%7B1%7Df%28%5Cfrac%7Bb-a%7D%7B2%7Dx&plus;%5Cfrac%7Bb&plus;a%7D%7B2%7D%29dx)

## Python code

The code of Gaussian Quadrature method is written in python script:

```python
from numpy import ones,copy,cos,tan,pi,linspace

def gaussxw(N):

    # Initial approximation to roots of the Legendre polynomial
    a = linspace(3,4*N-1,N)/(4*N+2)
    x = cos(pi*a+1/(8*N*N*tan(a)))

    # Find roots using Newton's method
    epsilon = 1e-15
    delta = 1.0
    while delta>epsilon:
        p0 = ones(N,float)
        p1 = copy(x)
        for k in range(1,N):
            p0,p1 = p1,((2*k+1)*x*p1-k*p0)/(k+1)
        dp = (N+1)*(p0-x*p1)/(1-x*x)
        dx = p1/dp
        x -= dx
        delta = max(abs(dx))

    # Calculate the weights
    w = 2*(N+1)*(N+1)/(N*N*(1-x*x)*dp*dp)

    return x,w

def f(x):
    return x**5 - 2*x + 1

N = 3
a,b = 0.0, 2.0

# Calculate the sample points and weights, then map them
# to the required integration domain
x,w = gaussxw(N)
xp = 0.5*(b-a)*x + 0.5*(b+a)
wp = 0.5*(b-a)*w

# Perform the integration
s = 0.0
for k in range(N):
    s += wp[k]*f(xp[k])
print(s)
8.66666666667
```

## Acknowledgement
The original wiki was created by [Howard Yanxon](https://github.com/yanxon/PHYS300/wiki/Gaussian-Quadrature), a graduate student in my class.
