Algebra is arithmetic that includes non numerical entities such as 2x + 5 = 25
you determine that x = 10 because 2 x 10 = 20 + 5 = 25.

it is NOT linear algebra if it has an exponential term.

Linear algebra is solving for an unknown in a system of linear equations.

First example: 

    1. Sheriff has a car moving at 180 km/h 
    2. Bank robber has a 150 km/h car and a five-minute head start
    3. How long does it take the sheriff to catch the robber?
    4. What distance will they have traveled at that point?
    5. (For simplicity sake, ignore traffic, acceleration etc. and assume it's a straight line.)

It could be solved with a graph like so:
![Graph solution](sheriff_robber.png)

or you can solve algebraically.

Equation 1: d = 2.5t
Equation 2: d = 3(t-5)

since both are equal to d you can set the expressions equal to each other
2.5t = 3(t-5)                  distribute 3 to the entities in the brackets
2.5t = 3t - 15                 move like terms to one side
2.5t - 3t = -15                solve
-0.5t = -15                    divide both -0.5t and -15 by -0.5 to isolate t
t = -15/-0.5 = 30min 

now that you've solved for t you can easily solve d

d = 2.5t = 2.5(30) = 75km

If the robber went at the same speed as the sheriff, there would be no solution and if they started at the same time there would be infinite solutions.
These are the only three options in linear algebra. One, no, or infinite solutions.

In a given system of equations there could be many equations and many unknowns in each equation. In the example above there is 2 equations and 2 unknowns.

With an example of finding the price of a house, there could be many features to solve for such as y intercept, distance to school, number of bedrooms etc.
y = a + bx1 + cx2 + ... + Mxm

the y intercept is an extra variable that allows us to have an average house price across all house prices that we end up solving for.
It is typically in machine learning models to have thousands of rows representing different houses and maybe a dozen features.
In contrast a deep learning model would have millions of rows and columns.

In the example equation, the x values are inputs into the model that you're using to predict the outcome y

To recap contemporary uses:
-Solving for unknowns in ML algos, including deep learning.
-Reducing dimensionality (e.g., principal component analysis)
-Ranking results (e.g., with eigenvector)
-Recommender systems (e.g., singular value decomposition, SVD)
-Natural language processors (e.g., SVD, matrix factorization)
    1. Topic modeling
    2. Semantic analysis

Complete lesson

Testing my understanding below

Second example:
    1. Courier leaves warehouse heading east at 4 km/m.
    2. 6 minutes later a drone leaves the same warehouse heading the same way at 6 km/m

d = 4t
d = 6(t-6)

4t = 6(t-6)
4t = 6t - 36
4t - 6t = 36
-2t = -36
t = 18m

d = 4t
d = 4 x 18
d = 72km


