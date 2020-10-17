On a working branch other than main:
* check the version and bump according to the latest github tagged release
* in the project root dir run `make all`
* push the working branch to github
* confirm Travis passes
* pull the working branch to main
* confirm the githubio docs update
* when everything is **perfect** upload all the files in `/data/*.*` to zenodo 
