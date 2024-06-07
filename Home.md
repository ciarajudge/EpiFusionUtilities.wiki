### Welcome to the EpiFusionUtilities wiki!

EpiFusionUtilities is a useful R package that helps in preparing parameter files for, running, and parsing the outputs of, [EpiFusion](https://github.com/ciarajudge/EpiFusion). This wiki lists the functions in the package and some usage information.

Tutorials on how to apply the EpiFusionUtilities functions are available on the [EpiFusion GitHub Wiki](https://github.com/ciarajudge/EpiFusion/wiki).

# Key Functions in the Package
## prepare_epifusion_data()
This function prepares a tree, given as an S3 phylo object, for EpiFusion analysis by adding 'time during outbreak' to the node and leaf labels. It also assigns 'time during outbreak' to the case incidence data making it easier to form the node in EpiFusion XML, and creates an EpiFusion XML containing your data in your working directory.


