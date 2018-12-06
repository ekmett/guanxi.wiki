# Vertex Separation for Constraint Programming

When considering really expensive constraints, it may well be worth it to consider
guessing early, at least when the constraints are expensive enough.

Consider using abstract interpretation for constraint programming.

We can build a sort of tower of abstract interpretation techniques that are well
suited to constraint programming.

```
  intervals -| octagons -| polyhedra -| presburger
```

with galois connections that for instance take inteverals to the 'octagon' that
just has no 45 degree cuts, or that take the octagon to the corresponding interval.

The costs get bigger and bigger as we go to the right. 

* Intervals are basically free but are a non-relational domain. The main headache is that if you want to compute intervals with floating point bounds we'd need something that supported properly rounding up/down floats, such as `crlibm` and/or `mpfr` to properly handle the domain.

* Octagons and zone give an O(n^3) to O(n^4) cost relational domain depending on if you are working in rationals or proper integer
constraints. 

* Polyhedra are O(2^n)

* Something here in the middle would look like quantified (mixed) integer programming. This should pick up another exponent.

* Preburger bounds are handled by solvers like `isl` the integer set library, and can 
be enumerated by tools like `barvinok`. The main headache with `isl` is that it works with a single threaded execution context, which makes work-stealing at the top level a bit difficult, and fine-grained work-stealing a complete non-starter. This should pick up another exponent still.

Consider maintaining constraints in one of these forms on disjoint islands of variables. When you learn a constraint between islands we merge the islands by union-find.

Once you start crossing into the polyedral domain, now the cost of adding a constraint can be proportional to O(2^n) in the number of variables you have. This means that it actually behooves you to take the time to consider all 2^n selections of subsets of your variables, and consider whether or not you could simply enumerate all of the k many cases that they'd have in common. One conservative bound is to dumb down to the interval domain, and just take the product of the interval sizes, enumerating things in a given domain is a conservative cost bound for all domains to the right in the model above. At the right-most extreme `barvinok` can actually affordably compute exact integer lattice point counts for Presburger constraints!

Let f be the cost of adding a constraint, e.g. f(n) = n^4 for integer octagons, or f(n) = 2^n for integer polyhedra. Given a vertex separator of cost k for the relational domain hypergraph (the meaning is peculiar to each constraint domain), then we can look at the cost of maintenance. If it partitions our n elements into components i and j such that k(f(i)+f(j)) < f(j), then it is worth ceasing full-on constraint propagation and just guessing now.
