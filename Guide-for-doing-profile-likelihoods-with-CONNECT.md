Follow this guide for doing profile likelihoods with CONNECT. This implementation will be updated, so things might change in the future. Stay tuned.

## Download and setup
Git clone the public repository

```
git clone https://github.com/AarhusCosmology/connect_public.git
```
and switch to the branch with profile likelihoods called `profile-likelihoods`

```
git fetch --all
git checkout profile-likelihoods
```

You should now be on the correct branch.

## Preparing the CONNECT model

Make sure to have a trained CONNECT model to use for the profile likelihoods. In this guide we will assume the model `example_model` has the six ΛCDM parameters 

```
['omega_b', 'omega_cdm', 'H0', 'ln10^{10}A_s', 'n_s', 'tau_reio']
```
and is placed in `/home/user/connect_public/trained_models/`. 

Do an MCMC run with Monte Python as described in the [README](https://github.com/AarhusCosmology/connect_public#22-using-a-trained-neural-network-for-mcmc) of the main branch. An hour with 4-6 chains is enough if using only Planck Lite. 
We assume the name of the output folder is `example_mcmc` and that the chain folder is located in `/home/user/montepython_public/chains/`. 

The MCMC run is used to determine which points to optimise in. We use the same binned histograms that Monte Python uses when analysing.

## Computing profile likelihoods
Open the file `jobscripts/profile_likelihood.js` which looks like

```
#!/bin/bash
#SBATCH --job-name=profile_triangle_plot
#SBATCH --partition=q48,q40,q36,q28
#SBATCH --mem-per-cpu=8g
#SBATCH --ntasks=500
#SBATCH --cpus-per-task=1
#SBATCH --time=04:50:00
#SBATCH --output=profile_likelihood.out
echo "========= Job started at `date` =========="

source activate ConnectEnvironment
ml load gcc openmpi

mpirun -np 500 python connect.py profile -m trained_models/<model_name> -c <chain_folder> -o <output_name>
# specify additional options (see 'python connect.py profile -h')
echo "========= Job finished at `date` =========="
```

Here you must customise the paths in the `mpirun` command. In this example, the line should be

```
mpirun -np 500 python connect.py profile -m /home/user/connect_public/trained_models/example_model -c /home/user/montepython_public/chains/example_mcmc -o example_profile
```
where the outputted profiles will be stored in `example_profile/`.

This script is set up to compute all 1D and 2D profile likelihoods, but most likely, you would like to choose which parameters to do profiles in. You can use the options `--only-1d` and `--only-global` to get only the 1D profiles or only the global optimum, respectively (Other options are available - see `python connect.py profile --help`).

If you would like to only compute profile likelihoods for a selection of parameters, e.g. `H0` and `omega_cdm`, you have to change the lines 232 and 233 in `connect.py`. By default, they look like this

```
(231)    ...
(232)    param_names = list(parameters_and_priors.keys())
(233)    param_indices = list(range(len(param_names)))
(234)    ...
```
and you have to change `param_names` to a list of the parameters you want, and `param_indices` to a list of the corresponding indices associated with the parameters (their ordering in the CONNECT model). In our example, this will be

```
(231)    ...
(232)    param_names   = ['H0', 'omega_cdm']
(233)    param_indices = [   2,           1]
(234)    ...
```

You can now run the job script. Remember to set the number of CPU-cores to something reasonable. Each 1D profile contains 50 points so if you only want 1D profiles for 2 parameters, the default of 500 CPU-cores is way too much. 

__NB__: Remember to change the number of cores in both the `#SBATCH --ntasks` line and in the `mpirun` command.

## Output from the profiles
After computing the profile likelihoods, you should now have an output folder (we called it `example_profile`), and within this all of the output should be in the form of `.txt` files.

All 1D profiles are in `.txt` files with the names of the corresponding parameters, e.g. `H0.txt`, and all 2D profiles are in `.txt` files with names containing both parameter's names separated by a dash, e.g. `H0-tau_reio.txt`. The global optimum is stored in the file `global_bestfit.txt`. Each file has a header so it is easy to import and plot in python (be aware that the points are not sorted in any particular order)

```
import numpy as np
import matplotlib.pyplot as plt

filename = 'example_profile/H0-omega_cdm.txt'
with open(filename, 'r') as f:
    header = list(f)[0].strip().split('\t')
data = np.loadtxt(filename, skiprows=1, unpack=True)
data_dict = {h: d for h,d in zip(header,data)}

plt.scatter(data_dict['H0'], data_dict['omega_cdm'],c=data_dict['loglike'])
plt.colorbar()
```

## Adding new points or recomputing old points
It can happen that a few of the optimisations fail and produce suboptimal points. These are easy to spot in the plotted profile likelihoods.

### Add new points
It might be that the histogram produced for the posteriors do not cover all of the profile likelihood in some parameters with significant volume effects. You can then add new points interactively with the script `connect_public/source/profile_likelihoods/add_points.py`. This is run with the profile output folder as a command line argument:

```
python add_points.py example_profile
```
This will open all 2D profiles as interactive plots, where you can simply click where you want new points to be computed. When you are done with one profile, simply close it and the next plot will appear. Continue through all the plots. 

This will produce a file called `add_points.txt` containing all the new points. You can then run your profile likelihood job script again with the option `--add-points <path to>/add_points.txt` in the `mpirun` command. This will compute all the new points and add them to the corresponding `.txt` files in the output folder.

### Recompute wrong points
You might need to recompute some of the points in the profile likelihoods. These are often easy to spot when plotting. You can choose which points to recompute interactively with the script `connect_public/source/profile_likelihoods/get_wrong_points.py`. This is run with the profile output folder as a command line argument:

```
python get_wrong_points.py example_profile
```
This will open all 2D profiles as interactive plots, where you can simply click on the points you want recomputed. When you are done with one profile, simply close it and the next plot will appear. Continue through all the plots. 

This will produce a file called `wrong_points.txt` containing all points to recompute. You can then run your profile likelihood job script again with the option `--recalculate <path to>/wrong_points.txt` in the `mpirun` command. This will recompute all the specified points and update them in the corresponding `.txt` files in the output folder.

#### Recompute failed points
Sometimes the optimisation can fail and output very high numbers. These are automatically removed when plotting interactively using the above-mentioned scripts because they differ by orders of magnitude. Failed points can be automatically detected and recomputed using the `--fix-points` flag. This does not read a secondary file as above, but scans through all the output to find failed points. The recomputed points are then updated in your output folder. Typically, a single run will fix all the points, but you might have to run it twice on rare occasions.