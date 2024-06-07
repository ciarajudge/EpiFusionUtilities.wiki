### Welcome to the EpiFusionUtilities wiki!

EpiFusionUtilities is a useful R package that helps in preparing parameter files for, running, and parsing the outputs of, [EpiFusion](https://github.com/ciarajudge/EpiFusion). This wiki lists the functions in the package and some usage information.

Tutorials on how to apply the EpiFusionUtilities functions are available on the [EpiFusion GitHub Wiki](https://github.com/ciarajudge/EpiFusion/wiki).

# Key Functions in the Package
### [prepare_epifusion_data()](https://github.com/ciarajudge/EpiFusionUtilities/wiki/load_raw_epifusion())
This function prepares a tree, given as an S3 phylo object, for EpiFusion analysis by adding 'time during outbreak' to the node and leaf labels. It also assigns 'time during outbreak' to the case incidence data making it easier to form the node in EpiFusion XML, and creates an EpiFusion XML containing your data in your working directory.

### [load_raw_epifusion()](https://github.com/ciarajudge/EpiFusionUtilities/wiki/load_raw_epifusion())
This function loads the result of an EpiFusion folder into an R list, with the key characteristics and results of the analysis included.

### [plot_likelihood_trace()](https://github.com/ciarajudge/EpiFusionUtilities/wiki/plot_likelihood_trace())
This function plots the likelihood trace of the chains of an EpiFusion analysis to assess convergence and help to select the burn-in proportion.

### [extract_posterior_epifusion()](https://github.com/ciarajudge/EpiFusionUtilities/wiki/extract_posterior_epifusion())
This function discards the burn-in from the MCMC samples enclosed in a raw EpiFusion object. The posterior samples, and Rhat and ESS statistics for the parameters of the analysis, are stored in a list.

### [run_epifusion()](https://github.com/ciarajudge/EpiFusionUtilities/wiki/run_epifusion())
This function runs EpiFusion from R, assuming you have java installed.

### [trajectory_table()](https://github.com/ciarajudge/EpiFusionUtilities/wiki/trajectory_table())
This function extracts a table with the mean and HPD intervals of infection and Rt trajectories from an EpiFusion posterior R object. You can provide the date from which you modelled if you want to have your 'Time' column in terms of dates.
