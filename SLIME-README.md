# Beat the slime mould — entry

`entry.py` designs a railway network from population data alone: a lattice candidate graph over populated ground, a greedily routed peak core, shortcut/cycle edges for direct trips and resilience, then coverage branches grown by newly covered people per km, with targets adapted to city size. Deterministic, no internet, reads only the input city file.

Practice score (5 cities): 79.8, real railway beaten in 5 of 5.
