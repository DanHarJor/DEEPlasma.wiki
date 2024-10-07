The purpose is to highlight the main goals of the DEEPlasma project.

Ultimate Goal: Linear gyrokinetic pedestal surrogate model (VTT) coupled with quasi-linear pedestal saturation rule (UA) for accurate pedestal diffusivities. The diffusivities model can be coupled with a transport model (ASTRA or TORAX) for a pedestal evolution model that can be used to determine the transport limited pedestal height.

# Linear Gyrokinetic Surrogate Model
## Classification and Regression strategy:
The GENE input space is mapped to instability classes and multiple regressors are trained to reproduce scalar GENE outputs such as instability growth-rate, frequency and diffusivities. 
 - Input Parameter Space
 - Stability Classification (stable vs MTM vs MHD-like vs ETG vs ITG/TEM)
 - Efficient Sampling Methods
   - Dimensionality Reduction (PCA, Autoencoders)
   - Utilising Experimental Data for efficient sampling (steady state or elm crash and growth?)
      - Using Data as Training Points, (Ho et al: https://doi.org/10.1063/5.0038290)
      - Sampling from GPR, gaussian posterior of experimental profiles (Chilenski: https://doi.org/10.1088/0029-5515/55/2/023012)
      - Performing dimensionality reduction with experimental data points.
   - Sparse Grids, Adaptive Sparse Grids (Great if smooth)
      - Dimensionally adaptive sparse grids, uses intrinsic lower dimensionality (Ionut Farcas: https://doi.org/10.1016/j.jcp.2020.109394)
      - Spatially Adaptive Sparse Grids, helps break smoothness assumption
   - Active Learning (specific to each model)
 - Models
   - SVM Classifier and Regressor
   - XGBoost, Classifier and Regressor
   - MLP, Classifier and Regressor




## Neural Operator
GENE initial value solver evolves the distribution function in time and observes the instabilities as they grow to determine the instability characteristics (growth-rate, diffusivity etc). A neural operator would be trained to evolve the distribution function and this evolution would be passed to GENE to determine the instability characteristics. Ulises is working on Fourier neural operators for another model and might be able to work on something similar for GENE. GENE saves the distribution function and its resolutions within the checkpoint files. How easy it will be to interpret these files is another question. I need to check with Tobias about asking GENE to be able to take a series of distribution functions as input. If we can recreate the GENE checkpoint files I don't foresee this being much of an issue.

This would be able to provide all of GENE's outputs and not only the few that we have chosen to train regressors for. Is this highly sought after? 
 
# Pedestal Saturation Rule
It is not expected that fitting to linear runs will be sufficient and experimental data utilisation will be needed to fit a quasi-linear saturation rule that can capture the non-linear physics within the pedestal.
