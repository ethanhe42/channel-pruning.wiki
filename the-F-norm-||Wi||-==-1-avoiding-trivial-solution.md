In Optimization part of our paper (Section 3.1), we mentioned:
> We also add a constrain ![a1](http://latex.codecogs.com/gif.latex?%5Cforall%20i%20%5Cleft%5ClVert%20W_i%5Cright%5CrVert_F%20%3D1) to this formulation, which avoids trivial solution.
> ![i0](https://github.com/yihui-he/images/blob/master/ca31c2f4df39529d749eee6d423daeaf.png?raw=true)

Given any solution, we can get better solution by fixing ![a2](http://latex.codecogs.com/gif.latex?W_i%5Cbeta_i) 
and making ![a3](http://latex.codecogs.com/gif.latex?%5Cbeta_i%20%5Cto%200).

Thus the L1 regularization term in Equ (2) becomes invalid. Then both optimization problems (2) and (4) satisfy, but no sparse solution is obtained. 
