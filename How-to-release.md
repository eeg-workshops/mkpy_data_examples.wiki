Notes:

There are two zenodo archives tracking this project. One archive tracks this github repo which has the source code and docs and auto-updates for each github release. The second archive has the sample data files which are too large for the github repo. These data files are generated programmatically on the local server via the Makefiles and manually uploaded to the zenodo archive following a github release.

Instructions: 

On a working branch other than main
* check the version and bump according to the latest github tagged release
* in the project root dir run `make all`
* push the working branch to github
* confirm Travis passes
* pull the working branch to main
* confirm the githubio docs update
* when everything is **perfect** 
  * do a github release tagged vMajor.Minor.Patch, the release will auto update the tracking archive on zenodo https://doi.org/10.5281/zenodo.3960350
  * do manual update of the zenodo data file archive and upload all the files in `/data/*.*` to the zenodo archive mkpy_data_examples 
    https://doi.org/10.5281/zenodo.3960356
