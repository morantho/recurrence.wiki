Recurrence homework



**Exercise 2**

1) Random
Created in r using rnorm(4000)
No embedding
No clear pattern

Embedding test
Increasing tau does not change the structure of RP.
Increasing m: RP is blank if tau is less than m. Increasing m (with tau) reduces number of points.

2) Periodic
Created in matlab with x= pi/10 divisions, 0 to 12*pi, such that y=sin(x)
No embedding
Checkered pattern

Embedding Test
Increasing m to 2 reduces perp lines. Anything further does not change structure.
Applying a tau which is a multiple of 10 creates the checked pattern, anything else just increases distance between lines for m>=2. Less lines for each multiple of 10 increase.


3) Auto-correlated stochastic
Created using filter(rnorm(4000),filter(1,3),circular=TRUE)

No embedding
Similar to random
Embedding test
Increasing m similar to random.
Increasing tau doesnt do anything

4) Chaotic
Created using fNonlinear package with R to generate Lorentz states

No embedding
Semi-periodic structure, some lines parallel to LOI

Embedding test
increasing either tau or m reduces the number of occurrences seen.

Recurrence threshold test for Chaotic: increasing threshold increases density of points for any given m, tau.

**EXERCISE 3**


_Part 1_

LAM=0 implies no laminarity in the system, i.e. there are no vertical lines in the recurrence plot. Therefore, a 10x10 matrix such that all pairs of odd rows and columns, and even rows and columns that equal 1 would have LAM=0. tt mat confirms that average vertical line length is zero in this case.

DET=1 implies there are diagonal structures everywhere. dl mat confirms there 

