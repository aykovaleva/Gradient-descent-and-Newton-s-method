Part of my Radboud University course.

Consider the function
h(x, y) = 100(y − x^2)^2 + (1 − x)^2

This function has a unique minimum at (x*,y*) = (1,1). At this point the function value is h(1,1)=0
1) Make a 3D-surface plot of the function h over the square [−2 ≤ x ≤ 2] × [−1 ≤ y ≤ 3].
2) Implement gradient descent for the function h. Take as initial point (x0 , y0 ) = (−1,1) , choose a
suitable step size η , a suitable number of iterations and run the algorithm. Monitor the trajectory
(xn , yn ) and the function value h(xn , yn ) at each iteration.
3) Try some different values of η, and try to find a good step size ηgood. 
a. Gradient descent with ηgood reaches a function value smaller than 10-4 in 10000 iterations
b. find in addition a little bit smaller step size ηsmaller and a little bit larger step size ηlarger so
that

i. Gradient descent with ηsmaller converges slower (i.e., the function value reached in
10000 iterations is higher than with ηgood – or – if the final function value is the same,
it is reached after a longer time).

ii. ηlarger is not too large, so that it does not diverge to infinity. However, it also does not
reach a function value as low as with ηgood

5) Make convergence plots (function values h(xn , yn ) versus iteration step n for the three step sizes
ηgood, ηsmaller , ηlarger. Use a logarithmic y-axis if needed to show the differences in convergence 
6) Make for the three step sizes plots of the trajectories on top of a contour plot of h. Also indicate the
position of the starting point (-1,1) as well as the position of the minimum (1,1) in each plot.
7) Implement Newton’s algorithm for the function h. Take the same initial point and run the algorithm.
Monitor the trajectory (xn , yn ) and the function value h(xn , yn ) at each iteration. Make a convergence
plot (using an appropriate number of iterations).
