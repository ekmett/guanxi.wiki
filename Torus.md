
Tori
-----

A place to do dancing links

Give me some kind of join semilattice, which we'll consider colors?
and a rejection filter on the colors

When we create items, they union-find their way together when you give me an
option that contains the items, thus every option belongs entirely to one
torus, and is implemented as a row of the torus. each item is a column of the
torus. the torus is maintained as a doubly-linked list using dancing links,
gluing tori together requires me to interleave their constraints, which
involves taking a product of tori, which is a table join on the overlapping
columns. use discrimination to compute it optimally?

Once we have a torus we can 'solve' it to enumerate all of the cases independent
of other tori. the solution then factors through the tori.

Similar to abstract interpretation for constraint programming, one could break
apart a large torus into two separate tori if the bridge between them (the
vertex separator) of the graph is small enough to compensate for the explosion in
this would require finding columns with few entries such that if you enumerate 
everything in them everything else is separated.

This would let us extend "early guessing" via vertex separation to dancing links.
