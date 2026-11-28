# Bisection Method (C++)

A C++ implementation of the bisection method for finding a root of a polynomial equation in a given interval.

## How it works

The bisection method uses the intermediate value theorem: if `f(a)` and `f(b)` have opposite signs, a root lies between them. The interval is halved repeatedly, keeping the half where the sign change is, until the interval is smaller than the required tolerance.

## What the code does

- `interval()` — scans a range and returns a sub-interval where the function changes sign, so you know a root is inside it.
- `approximation()` — bisects that interval until the result is within the required accuracy.
- `main()` — sets the function, the search range and the tolerance, then prints the approximate root.

## Run it

```bash
g++ -O2 main.cpp -o bisection
./bisection
```

## Stack

C++ (standard library only)
