Welcome to the 2017-cmp wiki!


#Write a function here to compute fibonacci number
def Fibonacci(N):
    '''
    This program is to calculate fibonacci number
    Input: N (must be a positive integer number) 
    output: the Fibonacci series
    '''

    Fib_series = []
    
    for i in range(1,N+1):
        if len(Fib_series)<=1:
            Fib_series.append(1)
        else:
            Fib_series.append(Fib_series[-1] + Fib_series[-2])
    return Fib_series

print(Fibonacci(-1))
print(Fibonacci(1))
print(Fibonacci(2))
print(Fibonacci(3))
print(Fibonacci(4))
print(Fibonacci(1000))