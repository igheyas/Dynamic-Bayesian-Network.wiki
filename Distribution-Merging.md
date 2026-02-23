Problem: 
1. We want estimate the probability of a class being true. 

2. So we used MCMC to sample parameter sets for say 5 BBNs. 

3. Now each BBN predicts the posterior distribution of the class's probability of being true.

4. Each distributions X-axis contains probability values and Y-axis contains the likelihood of that probability being the true probability.

Now our objective is to merge all 5 posterior distribution into one. How we can do that. One approach is Numerical Integration approach (Exact) and another approach is moment matching approach. 

So let's understand Numerical Integration approach first.

Option 3: Numerical Integration (Exact)