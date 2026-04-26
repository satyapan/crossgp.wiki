# GPR on visibility cube

### Import module
```
from crossgp import *
```

### SharedBaselineSampler (v0.1.5)

Perform cross-GPR using separate kernels for different uv annuli, connected using wedge_parametrization. Optionally specify scaling factor rho connecting specific coherent an incoherent components

#### Step 1: Initialize
```
sampler = BaselineSampler(data_nights, kerns, noise_nights, param_names, prior_bounds, umin, umax, uv_bins_du, k_eor=None, bl_noise=True)
```
Arguments  
- data_nights (list): List of two ps_eor.datacube.CartDataCube objects, corresponding to first and second night data cubes.  
- kerns (list): List of two GPy.kern objects, for coherent and incoherent parts.  
- noise_nights (list): List of two ps_eor.datacube.CartDataCube objects, corresponding to first and second night noise cubes.  
- param_names (list): List of two lists, containing hyperparameter names (e.g. 'name.lengthscale') that are optimized. First list is for coherent part and second for incoherent part. 
- prior_bounds (list): List of three dicts: [coh_dict, inc_dict] plus an optional noise_alpha dict. coh_dict maps coherent param names to priors, inc_dict maps incoherent param names to priors. Priors can be GPy prior objects or floats (fixed values). If a variance parameter has a corresponding '.rho' parameter in the coherent dict, it will treat that variance as the total variance and sample the '.rho' parameter as the fraction of variance that is coherent (the rest being incoherent). If either coherent or incoherent kernels has only one component, the hyperparameter names should be specified without the preceeding kernel name (e.g. 'lengthscale'). If you want wedge parametrization for 'name.lengthscale', replace it by the pair 'name.angle', 'name.delay_buffer'. An optional third dict {'noise_alpha': prior} enables sampling of the noise scaling parameter.
- umin (float): Minimum uv
- umax (float): Maximum uv
- uv_bins_du (float): uv bin spacing for which separate kernels are used
- k_eor (ml_gpr.VAEKernTorch): The VAE kernel used to generate the EoR covariance.
- bl_noise (bool): Use different noise variances for the different baseline groups.

#### Step 2: Run sampler
```
sampler.run_sampler(nwalkers=50, nsteps=200, discard=100, emcee_moves='kde', ncores=1)
```
Arguments  
- nwalkers (int): Number of walkers  
- nsteps (int): Number of MCMC steps  
- discard (int): Number of steps to discard from the end.  
- emcee_moves (str): The moves algorithm to use in EnsembleSampler. Two options: 'stretch' and 'kde'.  
- ncores (int): The number of cpu cores to parallelize over ('max' uses the maximum available cores)
---

#### Step 3: Get spherical power spectrum
```
sampler.get_ps3d(ps_gen, kbins, pred_name, coh=True, kind='dist', discard=None, n_pick=100, subtract_from=None, combine=False)
```
Arguments  
- ps_gen (ps_eor.pspec.PowerSpectraCart): Power spectrum generator object from ps_eor.  
- kbins (list): List of k bin edges.  
- pred_name (list): If coh=True or False, provide a single list of kernel names. If coh='mixed', provide a list of two lists: coherent and incoherent
- coh (bool or str): If the pred_name is - completely coherent: coh=True, completely incoherent: coh=False, contains coherent and incoherent parts: coh='mixed'  
- kind (str): Sampling method of visibility cubes. Two options - 'dist': Sample from predicitve distribution at MAP hyperparameter estimate; 'hyp': Sample from full hyperparameter posterior distribution.  
- n_pick (int): Number of visibility cubes to sample.  
- subtract_from (list): The data cube from which to subtract the specified component(s). If None, the component is returned.  
  - If one ps_eor.datacube.CartDataCube object is provided, coh must be True, and the component is subtracted from that data cube  
  - If a list of two ps_eor.datacube.CartDataCube objects are provided, same coherent component is subtracted from both cubes, separate incoherent components are subtracted from the two cubes.  
- combine (bool): If True, ps for average cubes for two nights is returned.  

---

#### Step 4: Get cylindrical power spectrum
```
sampler.get_ps2d(ps_gen, pred_name, coh=True, kind='dist', discard=None, n_pick=100, subtract_from=None, combine=False)
```
Arguments  
- ps_gen (ps_eor.pspec.PowerSpectraCart): Power spectrum generator object from ps_eor.  
- pred_name (list): If coh=True or False, provide a single list of kernel names. If coh='mixed', provide a list of two lists: coherent and incoherent
- coh (bool or str): If the pred_name is - completely coherent: coh=True, completely incoherent: coh=False, contains coherent and incoherent parts: coh='mixed'  
- kind (str): Sampling method of visibility cubes. Two options - 'dist': Sample from predicitve distribution at MAP hyperparameter estimate; 'hyp': Sample from full hyperparameter posterior distribution.  
- discard (int): Number of burn-in steps to discard from MCMC samples.  
- n_pick (int): Number of visibility cubes to sample.  
- subtract_from (list): The data cube from which to subtract the specified component(s). If None, the component is returned.  
  - If one ps_eor.datacube.CartDataCube object is provided, coh must be True, and the component is subtracted from that data cube  
  - If a list of two ps_eor.datacube.CartDataCube objects are provided, same coherent component is subtracted from both cubes, separate incoherent components are subtracted from the two cubes.  
- combine (bool): If True, ps for average cubes for two nights is returned.
---

### BaselineSampler

Perform cross-GPR using separate kernels for different uv annuli, connected using wedge_parametrization.

#### Step 1: Initialize
```
sampler = BaselineSampler(data_nights, kerns, noise_nights, param_names, prior_bounds, umin, umax, uv_bins_du, k_eor=None, bl_noise=True)
```
Arguments  
- data_nights (list): List of two ps_eor.datacube.CartDataCube objects, corresponding to first and second night data cubes.  
- kerns (list): List of two GPy.kern objects, for coherent and incoherent parts.  
- noise_nights (list): List of two ps_eor.datacube.CartDataCube objects, corresponding to first and second night noise cubes.  
- param_names (list): List of two lists, containing hyperparameter names (e.g. 'name.lengthscale') that are optimized. First list is for coherent part and second for incoherent part. 
- prior_bounds (list): List of three dicts: [coh_dict, inc_dict] plus an optional noise_alpha dict. coh_dict maps coherent param names to priors, inc_dict maps incoherent param names to priors. Priors can be GPy prior objects or floats (fixed values). If either coherent or incoherent kernels has only one component, the hyperparameter names should be specified without the preceeding kernel name (e.g. 'lengthscale'). If you want wedge parametrization for 'name.lengthscale', replace it by the pair 'name.angle', 'name.delay_buffer'. An optional third dict {'noise_alpha': prior} enables sampling of the noise scaling parameter.
- umin (float): Minimum uv
- umax (float): Maximum uv
- uv_bins_du (float): uv bin spacing for which separate kernels are used
- k_eor (ml_gpr.VAEKernTorch): The VAE kernel used to generate the EoR covariance.
- bl_noise (bool): Use different noise variances for the different baseline groups.

#### Step 2: Run sampler
```
sampler.run_sampler(nwalkers=50, nsteps=200, discard=100, emcee_moves='kde', ncores=1)
```
Arguments  
- nwalkers (int): Number of walkers  
- nsteps (int): Number of MCMC steps  
- discard (int): Number of steps to discard from the end.  
- emcee_moves (str): The moves algorithm to use in EnsembleSampler. Two options: 'stretch' and 'kde'.  
- ncores (int): The number of cpu cores to parallelize over ('max' uses the maximum available cores)
---

#### Step 3: Get spherical power spectrum
```
sampler.get_ps3d(ps_gen, kbins, pred_name, coh=True, kind='dist', discard=None, n_pick=100, subtract_from=None, combine=False)
```
Arguments  
- ps_gen (ps_eor.pspec.PowerSpectraCart): Power spectrum generator object from ps_eor.  
- kbins (list): List of k bin edges.  
- pred_name (list): If coh=True or False, provide a single list of kernel names. If coh='mixed', provide a list of two lists: coherent and incoherent
- coh (bool or str): If the pred_name is - completely coherent: coh=True, completely incoherent: coh=False, contains coherent and incoherent parts: coh='mixed'  
- kind (str): Sampling method of visibility cubes. Two options - 'dist': Sample from predicitve distribution at MAP hyperparameter estimate; 'hyp': Sample from full hyperparameter posterior distribution.  
- n_pick (int): Number of visibility cubes to sample.  
- subtract_from (list): The data cube from which to subtract the specified component(s). If None, the component is returned.  
  - If one ps_eor.datacube.CartDataCube object is provided, coh must be True, and the component is subtracted from that data cube  
  - If a list of two ps_eor.datacube.CartDataCube objects are provided, same coherent component is subtracted from both cubes, separate incoherent components are subtracted from the two cubes.  
- combine (bool): If True, ps for average cubes for two nights is returned.  

---

#### Step 4: Get cylindrical power spectrum
```
sampler.get_ps2d(ps_gen, pred_name, coh=True, kind='dist', discard=None, n_pick=100, subtract_from=None, combine=False)
```
Arguments  
- ps_gen (ps_eor.pspec.PowerSpectraCart): Power spectrum generator object from ps_eor.  
- pred_name (list): If coh=True or False, provide a single list of kernel names. If coh='mixed', provide a list of two lists: coherent and incoherent
- coh (bool or str): If the pred_name is - completely coherent: coh=True, completely incoherent: coh=False, contains coherent and incoherent parts: coh='mixed'  
- kind (str): Sampling method of visibility cubes. Two options - 'dist': Sample from predicitve distribution at MAP hyperparameter estimate; 'hyp': Sample from full hyperparameter posterior distribution.  
- discard (int): Number of burn-in steps to discard from MCMC samples.  
- n_pick (int): Number of visibility cubes to sample.  
- subtract_from (list): The data cube from which to subtract the specified component(s). If None, the component is returned.  
  - If one ps_eor.datacube.CartDataCube object is provided, coh must be True, and the component is subtracted from that data cube  
  - If a list of two ps_eor.datacube.CartDataCube objects are provided, same coherent component is subtracted from both cubes, separate incoherent components are subtracted from the two cubes.  
- combine (bool): If True, ps for average cubes for two nights is returned.
---


### SharedVisSampler

Perform cross-GPR without baseline dependence on any parameter, and without noise scaling.

#### Step 1: Initialize
```
sampler = SharedVisSampler(data_nights, kerns, noise_nights, param_names, prior_bounds)
```
Arguments  
- data_nights (list): List of two ps_eor.datacube.CartDataCube objects, corresponding to first and second night data cubes.  
- kerns (list): List of two GPy.kern objects, for coherent and incoherent parts.  
- noise_nights (list): List of two ps_eor.datacube.CartDataCube objects, corresponding to first and second night noise cubes.  
- param_names (list): List of two lists, containing hyperparameter names that are optimized. First list is for coherent part and second for incoherent part.  
- prior_bounds (list): Single list of GPy.prior objects, one for each hyperparameter that is optimized, in same order as param_names: coherent first, incoherent next.  

#### Step 2: Run sampler
```
sampler.run_sampler(nwalkers=50, nsteps=200, discard=100, emcee_moves='stretch')
```
Arguments  
- nwalkers (int): Number of walkers  
- nsteps (int): Number of MCMC steps  
- discard (int): Number of steps to discard from the end.  
- emcee_moves (str): The moves algorithm to use in EnsembleSampler. Two options: 'stretch' and 'kde'.  

---

#### Step 3: Get spherical power spectrum
```
sampler.get_ps3d(ps_gen, kbins, pred_name, coh=True, kind='dist', discard=None, n_pick=100, subtract_from=None, combine=False)
```
Arguments  
- ps_gen (ps_eor.pspec.PowerSpectraCart): Power spectrum generator object from ps_eor.  
- kbins (list): List of k bin edges.  
- pred_name (list): If coh=True or False, provide a single list of kernel names. If coh='mixed', provide a list of two lists: coherent and incoherent
- coh (bool or str): If the pred_name is - completely coherent: coh=True, completely incoherent: coh=False, contains coherent and incoherent parts: coh='mixed'  
- kind (str): Sampling method of visibility cubes. Two options - 'dist': Sample from predicitve distribution at MAP hyperparameter estimate; 'hyp': Sample from full hyperparameter posterior distribution.  
- n_pick (int): Number of visibility cubes to sample.  
- subtract_from (list): The data cube from which to subtract the specified component(s). If None, the component is returned.  
  - If one ps_eor.datacube.CartDataCube object is provided, coh must be True, and the component is subtracted from that data cube  
  - If a list of two ps_eor.datacube.CartDataCube objects are provided, same coherent component is subtracted from both cubes, separate incoherent components are subtracted from the two cubes.  
- combine (bool): If True, ps for average cubes for two nights is returned.  

---

#### Step 4: Get cylindrical power spectrum
```
sampler.get_ps2d(ps_gen, pred_name, coh=True, kind='dist', discard=None, n_pick=100, subtract_from=None, combine=False)
```
Arguments  
- ps_gen (ps_eor.pspec.PowerSpectraCart): Power spectrum generator object from ps_eor.  
- pred_name (list): If coh=True or False, provide a single list of kernel names. If coh='mixed', provide a list of two lists: coherent and incoherent
- coh (bool or str): If the pred_name is - completely coherent: coh=True, completely incoherent: coh=False, contains coherent and incoherent parts: coh='mixed'  
- kind (str): Sampling method of visibility cubes. Two options - 'dist': Sample from predicitve distribution at MAP hyperparameter estimate; 'hyp': Sample from full hyperparameter posterior distribution.  
- discard (int): Number of burn-in steps to discard from MCMC samples.  
- n_pick (int): Number of visibility cubes to sample.  
- subtract_from (list): The data cube from which to subtract the specified component(s). If None, the component is returned.  
  - If one ps_eor.datacube.CartDataCube object is provided, coh must be True, and the component is subtracted from that data cube  
  - If a list of two ps_eor.datacube.CartDataCube objects are provided, same coherent component is subtracted from both cubes, separate incoherent components are subtracted from the two cubes.  
- combine (bool): If True, ps for average cubes for two nights is returned.
---

# General GPR

### Import module
```
from crossgp import *
```

---

### SharedSampler

#### Step 1: Initialize
```
sampler = SharedSampler(freqs, Y_all, kerns, noise_var, param_names, prior_bounds, diag=False)
```
Arguments  
- freqs (list): List of frequencies (can be any domain)  
- Y_all (array): Multiple realizations of input signal are stacked horizontally forming each data set. Two such data sets are vertically stacked to form Y_all.  
- kerns (list): List of two kernels. First is coherent and second is incoherent.  
- noise_var (float): The noise variance  
- param_names (list): List of two lists, containing hyperparameter names that are optimized. First list is for coherent and second for incoherent kernel.  
- prior_bounds (list): List of GPy.prior objects, one for each hyperparameter that is optimized, in order: coherent first, incoherent next.  
- diag (bool): If True, cross covariances are not used.  

#### Step 2: Run sampler
```
sampler.run_sampler(initial_position, nwalkers=50, nsteps=50, discard=10)
```
Arguments  
- initial_position (list): List of initial values of hyperparameters that are optimized  
- nwalkers (int): Number of walkers  
- nsteps (int): Number of MCMC steps  
- discard (int): Number of steps to discard from the end

---

### SharedDiagSampler

#### Step 1: Initialize
```
sampler = SharedDiagSampler(freqs, Y_all, kerns, noise_var, param_names, prior_bounds)
```
Arguments  
- freqs (list): List of frequencies (can be any domain)  
- Y_all (array): Multiple realizations of input signal are stacked horizontally forming each data set. Two such data sets are vertically stacked to form Y_all.  
- kerns (list): List of two kernels, for the two datasets  
- noise_var (float): The noise variance  
- param_names (list): List of strings containing the linked hyperparameters that are optimized  
- prior_bounds (list): List of tuples containing the linked uniform prior bounds    

#### Step 2: Run sampler
```
sampler.run_sampler(initial_position, nwalkers=50, nsteps=50, discard=10)
```
Arguments  
- initial_position (list): List of initial values of hyperparameters that are optimized  
- nwalkers (int): Number of walkers  
- nsteps (int): Number of MCMC steps  
- discard (int): Number of steps to discard from the end  

---

### DiagSampler

#### Step 1: Initialize
```
sampler = DiagSampler(freqs, Y_all, kerns, noise_var, param_names, prior_bounds)
```
Arguments  
- freqs (list): List of frequencies (can be any domain)  
- Y_all (array): Multiple realizations of input signal are stacked horizontally forming each data set. Two such data sets are vertically stacked to form Y_all.  
- kerns (list): List of two kernels, for the two datasets  
- noise_var (float): The noise variance  
- param_names (list): List of two lists, for first and second data set. Each list contains strings with names of the hyperparameters that are optimized  
- prior_bounds (list): List of tuples containing uniform prior bounds    

#### Step 2: Run sampler
```
sampler.run_sampler(initial_position, nwalkers=50, nsteps=50, discard=10)
```
Arguments  
- initial_position (list): List of initial values of hyperparameters that are optimized  
- nwalkers (int): Number of walkers  
- nsteps (int): Number of MCMC steps  
- discard (int): Number of steps to discard from the end  

---

### GPHyperparameterSampler

#### Step 1: Initialize
```
sampler = GPHyperparameterSampler(freqs, Y_all, kernel, noise_variance, param_names, prior_bounds)
```
Arguments  
- freqs (list): List of frequencies (can be any domain)  
- Y_all (array): Multiple realizations of input signal, stacked horizontally  
- kernel (GPy.kern): The GP kernel  
- noise_variance (float): The noise variance  
- param_names (list): List of strings containing the hyperparameters that are optimized  
- prior_bounds (list): List of tuples containing uniform prior bounds    

#### Step 2: Run sampler
```
sampler.run_sampler(initial_position, nwalkers=50, nsteps=50, discard=10)
```
Arguments  
- initial_position (list): List of initial values of hyperparameters that are optimized  
- nwalkers (int): Number of walkers  
- nsteps (int): Number of MCMC steps  
- discard (int): Number of steps to discard from the end  
