# Checking for convergence  

There are several ways to go about this. You can do one or all ( to be completely sure that you have a converged result)  

### Check the shape of free energy curve  
Generate free energy curves, every few steps using the "stride" option. This allows you to see the development of the free energy curve overtime. When the profile doesn't change significantly (changes less than kT), the curve is considered as converged.     
   
**Sample command**    
`plumed sum_hills --hills HILLS --stride 300 --mintozero --outfile fes --idw ARG1 --kt 2.5`   
    
Here, I am generating a 1 dimensional free energy curve for the variable ARG1 (it has to be one of the variable that you are biasing). I can then use gnuplot, or other plotting devices, to see their shape.  
**Note** Use --mintozero option to ensure there is no offset between curves.  
    
   
### Check the positions of hills
This step ensures that your simulation has explored the highest energy spaces too. If it doesn't explore the high energy spaces, it will not report the correct values for those areas. Although this shouldn't affect the minima ( if that's your main focus).  
  
**Sample command**  
`plumed sum_hills --hills HILLS --mintozero --kt 2.5,2.5 --outfile fes.dat  # Gives a 2D free energy surface`  
`gnuplot`  
`p 'fes.dat' u 1:2:3 w image, 'HILLS' 2:3:(max_energy) ev 10   # Plots hill positions on top of the 2D plot`  
  
**Note** Use a value greater than/equal to the maximum value of energy on your plot, instead of  max_energy   
  
  
### Check the progression of hills sizes  
If you plot the hill height versus time, the hill heights should be decreasing with time till they reach a steady state.  
  
  
### Check the relative height of basins  
For a more aggressive/quantitative check, get the **Boltzmann thermal** average free energy of two minimas on your plot. Plot the difference of these averages as a function of time. The difference should be less than kT for converged simulations.  