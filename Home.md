## General sampler

### Import module
```
from crossgp import *
```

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

#### Step 3: Predict
```
sampler.predict(kern_pred)
```
Arguments  
- kern_pred: GPy.kern to predict with  

---

### DiagSampler

#### Step 1: Initialize
```
sampler = DiagSampler(freqs, Y_all, kerns, noise_var, param_names, prior_bounds)
```
Arguments  
- freqs (list)  
- Y_all (array): Two datasets stacked vertically  
- kerns (list): List of two kernels, for the two datasets  
- noise_var (float)  
- param_names (list): Two lists of hyperparameter names  
- prior_bounds (list): List of prior bounds  

#### Step 2: Run sampler
```
sampler.run_sampler(initial_position, nwalkers=50, nsteps=50, discard=10)
```

---

### SharedDiagSampler

#### Step 1: Initialize
```
sampler = SharedDiagSampler(freqs, Y_all, kerns, noise_var, param_names, prior_bounds)
```
Arguments  
- freqs (list)  
- Y_all (array): Two datasets stacked vertically  
- kerns (list): List of two kernels  
- noise_var (float)  
- param_names (list): Linked hyperparameter names  
- prior_bounds (list): Linked prior bounds  

#### Step 2: Run sampler
```
sampler.run_sampler(initial_position, nwalkers=50, nsteps=50, discard=10)
```

---

### SharedSampler

#### Step 1: Initialize
```
sampler = SharedSampler(freqs, Y_all, kerns, noise_var, param_names, prior_bounds, diag=False)
```
Arguments  
- freqs (list)  
- Y_all (array): Two datasets stacked vertically  
- kerns (list): [coherent, incoherent]  
- noise_var (float)  
- param_names (list): Two lists of hyperparameter names  
- prior_bounds (list): List of GPy.prior objects  
- diag (bool): If True, cross covariances are not used  

#### Step 2: Run sampler
```
sampler.run_sampler(initial_position, nwalkers=50, nsteps=50, discard=10)
```

#### Step 3: Predict coherent component
```
sampler.predict_coh()
```

#### Step 4: Predict incoherent component
```
sampler.predict(kern_pred)
```


## Viscube sampler

### Import module
```python
from crossgp import *
```

---

### SharedVisSampler

#### Step 1: Initialize
```
sampler = SharedVisSampler(data_nights, kerns, noise_nights, param_names, prior_bounds)
```
Arguments  
- data_nights (list): Two `ps_eor.datacube.CartDataCube` objects  
- kerns (list): Two `GPy.kern` objects [coherent, incoherent]  
- noise_nights (list): Two `ps_eor.datacube.CartDataCube` objects  
- param_names (list): Two lists of hyperparameter names  
- prior_bounds (list): One list of `GPy.prior` objects, coherent first, then incoherent  

#### Step 2: Run sampler
```
sampler.run_sampler(nwalkers=50, nsteps=200, discard=100, emcee_moves='stretch')
```
Arguments  
- nwalkers (int): Number of walkers  
- nsteps (int): Number of MCMC steps  
- discard (int): Number of steps to discard from the end  
- emcee_moves (str): Move algorithm to use in `EnsembleSampler`, options: `'stretch'` or `'kde'`  

---

#### Step 3: Get spherical power spectrum
```
sampler.get_ps3d(ps_gen, kbins, pred_name, coh=True, kind='dist', discard=None, n_pick=100, subtract_from=None, combine=False)
```
Arguments  
- `ps_gen` (`ps_eor.pspec.PowerSpectraCart`): Power spectrum generator  
- `kbins` (list): List of k bin edges  
- `pred_name` (list):  
  - If `coh=True` or `False`, provide list of kernel names  
  - If `coh='mixed'`, provide a list of two lists: `[[coherent], [incoherent]]`  
- `coh` (bool or str):  
  - `True`: fully coherent component  
  - `False`: fully incoherent  
  - `'mixed'`: contains both coherent and incoherent parts  
- `kind` (str): `'dist'` for posterior prediction, `'hyp'` for hyperparameter sampling  
- `n_pick` (int): Number of cubes to sample  
- `subtract_from` (list or cube):  
  - If `None`, return component  
  - If a single cube: subtract from that (coherent only)  
  - If list of two: subtract from both nights (incoherent allowed)  
- `combine` (bool): If `True`, returns PS for averaged cube over two nights  

---

#### Step 4: Get cylindrical power spectrum
```python
sampler.get_ps2d(ps_gen, pred_name, coh=True, kind='dist', discard=None, n_pick=100, subtract_from=None, combine=False)
```

Arguments  
- `ps_gen` (`ps_eor.pspec.PowerSpectraCart`): Power spectrum generator object from `ps_eor`  
- `pred_name` (list):  
  - If `coh=True` or `False`, provide a list of kernel names  
  - If `coh='mixed'`, provide a list of two lists: `[[coherent], [incoherent]]`  
- `coh` (bool or str):  
  - `True`: the component is fully coherent  
  - `False`: the component is fully incoherent  
  - `'mixed'`: the component contains both coherent and incoherent parts  
- `kind` (str): Sampling method for visibility cubes  
  - `'dist'`: sample from GP posterior at MAP hyperparameters  
  - `'hyp'`: sample from full hyperparameter posterior distribution  
- `discard` (int or None): Number of burn-in steps to discard from MCMC samples. If `None`, uses internal default  
- `n_pick` (int): Number of visibility cube samples to generate  
- `subtract_from` (None, object, or list):  
  - If `None`, returns only the predicted component  
  - If a single `CartDataCube` object, must be used with `coh=True`; the predicted component is subtracted from that cube  
  - If a list of two cubes, coherent component is subtracted from both; incoherent components are subtracted individually  
- `combine` (bool):  
  - If `True`, returns the power spectrum of the averaged cube across both nights  
  - If `False`, returns separate power spectra per night

