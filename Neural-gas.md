The **Neural gas** network uses an adaptation rule based on the neighborhood ranking of the cluster centers or weight vectors ![](https://latex.codecogs.com/gif.latex?w_i) for a given data vector ![](https://latex.codecogs.com/gif.latex?v). Each time a data vector ![](https://latex.codecogs.com/gif.latex?v) is presented, we determine the **neighborhood ranking** ![](https://latex.codecogs.com/gif.latex?%28w_%7Bi0%7D%2C%20w_%7Bi1%7D%2C%20...%20%2C%20w_%7Bi%28N-1%29%7D%29) of the reference vectors with ![](https://latex.codecogs.com/gif.latex?w_%7Bi0%7D) being the closest to ![](https://latex.codecogs.com/gif.latex?v), ![](https://latex.codecogs.com/gif.latex?w_%7Bi1%7D) being the second closest to ![](https://latex.codecogs.com/gif.latex?v) and ![](https://latex.codecogs.com/gif.latex?w_%7Bik%7D) being the reference vector for which there are ![](https://latex.codecogs.com/gif.latex?k) vectors ![](https://latex.codecogs.com/gif.latex?w_j) such that ![](https://latex.codecogs.com/gif.latex?%5Cleft%20%5C%7C%20v-w_j%20%5Cright%20%5C%7C%3C%20%5Cleft%20%5C%7C%20v-w_%7Bik%7D%20%5Cright%20%5C%7C]).   

If we denote the number ![](https://latex.codecogs.com/gif.latex?k) associated with each vector ![](https://latex.codecogs.com/gif.latex?w_i) by ![](https://latex.codecogs.com/gif.latex?k_i%28v%2Cw%29), the adaptation step for ![](https://latex.codecogs.com/gif.latex?w_i) is given by  

![](https://latex.codecogs.com/gif.latex?%5CDelta%20w_i%20%3D%20%5Cvarepsilon%20h_%5Ctau%20%28k_i%28v%2Cw%29%29%28v-w_i%29%2C%20i%3D1%2C2%2C..%2CN.)   
where ![](https://latex.codecogs.com/gif.latex?%5Ctau) = time constant and ![](https://latex.codecogs.com/gif.latex?%5Cvarepsilon) = step size.  

![](https://latex.codecogs.com/gif.latex?%5Ctau) and ![](https://latex.codecogs.com/gif.latex?%5Cvarepsilon) are time varying as shown below.  

![](https://latex.codecogs.com/gif.latex?%5Ctau%28t%29%20%3D%20%5Ctau_i%20%28%5Cfrac%7B%5Ctau%20_f%7D%7B%5Ctau%20_i%7D%29%5E%7B%5Cfrac%7Bt%7D%7Bt_%7Bmax%7D%7D%7D) and ![](https://latex.codecogs.com/gif.latex?%5Cvarepsilon%20%28t%29%20%3D%20%5Cvarepsilon%20_i%20%28%5Cfrac%7B%5Cvarepsilon%20_f%7D%7B%5Cvarepsilon%20_i%7D%29%5E%5Cfrac%7Bt%7D%7Bt_%7Bmax%7D%7D).  
where ![](https://latex.codecogs.com/gif.latex?t) is the current iteration number and ![](https://latex.codecogs.com/gif.latex?t_{max}) is the total number of iterations.  

In the experiments performed, I assumed ![](https://latex.codecogs.com/gif.latex?h_%5Ctau%20%28k_i%28v%2Cw%29%29%29%20%3D%20e%5E%7B-%5Cfrac%7Bk_i%28v%2Cw%29%7D%7B%5Ctau%20%7D%7D). The algorithm can be summarized as follows.  

**1.** Initialize the cluster centers or the reference vectors arbitrarily.  
  
**2.** Calculate the neighborhood ranking ![](https://latex.codecogs.com/gif.latex?%28w_%7Bi0%7D%2C%20w_%7Bi1%7D%2C%20...%20%2C%20w_%7Bi%28N-1%29%7D%29) of the reference weight vectors for an input vector ![](https://latex.codecogs.com/gif.latex?v). Based on this, assign ![](https://latex.codecogs.com/gif.latex?k) to each of the weight vectors. Update the weight vectors according to equation shown above. This is to be done for all the vectors ![](https://latex.codecogs.com/gif.latex?v) of the input set.  

**3.** Perform step 2 as many times the number of epochs.




