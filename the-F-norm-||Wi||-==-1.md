In Optimization part of our paper (Section 3.1), we mentioned:
> We also add a constrain ![a1](http://www.sciweavers.org/tex2img.php?eq=%5Cforall%20i%20%5Cparallel%20W_i%20%5Cparallel_F%20%3D1&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0) to this formulation, which avoids trivial solution.

Given any solution, we can get better solution by fixing ![a2](http://www.sciweavers.org/tex2img.php?eq=W_iB_i&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0) 
and making ![a3](http://www.sciweavers.org/tex2img.php?eq=B_i%20%5Cto%200&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0).

Thus the L1 regularization term in Equ (2) becomes invalid. Then both optimization problems (2) and (4) satisfy, but no sparse solution is obtained. 
