Notes.

This project contains jupyter notebook docs and many large (10s of MBs) sample data files. The data files are too large for github so this repo only contains the project source code, notebooks, and sphinx/nbsphinx generated html docs. The sample data files are housed separately in a Zenodo archive.

GitHub repository. The current release branch is "main". The solid next steps and work in progress that runs ahead of main between releases is on branch "dev". New work for source and docs is done on a local working branch not named dev or main.

Semantic versioning. The single-source semantic version string Major.Minor.Patch for the project is in _version.txt and manually updated prior to the tagged github release. So when the main branch _version.txt is M.N.P, the dev branch _version.txt should increment the patch M.N.P+1  (usually, or minor rarely or major very rarely).

Releasing. When ready, the local working branch is pushed to github and pulled into **dev** for testing and review. When everything checks out, dev is pulled into main and (immediately) a new tagged vMajor.Minor.Patch version is released. The tagged release triggers TravisCI to deploy the docs to gh-pages, the corresponding data files for the release are manually uploaded to Zenodo as a new version.

Zenodo archives. There are two zenodo archives for this project. One archive tracks this github repo which has the source code and docs and auto-updates on each github release. The second archive has the sample data files which are too large for the github repo. These data files are generated programmatically on the local server via the Makefiles and manually uploaded to the zenodo archive following a github release.


Development and release instructions. 

**Warning: Tagged releases are relatively rare and done with care. Zenodo is an archive, uploads are permanent. Once uploaded, always uploaded. Every tagged github release triggers an upload to Zenodo which means any glitchy and bobbled releases will be logged for eternity. The dev branch exists to make sure things are good before pulling into main. The manual tagged release plan exists to make sure things are good on main before uploading to Zenodo.**


On a local working branch other than main or dev
* check the _version.txt file and semantically bump the version string relative to the **latest github tagged release**.
* in the project root dir run `make all` and verify the sphinx+nbsphinx generated files in docs/build/html updated correctly.
* push the working branch to github and check that the new work made it past .gitignore and doesn't have extraneous junk.
* pull the working branch to dev and confirm TravisCI passes.
* pull dev into main
* confirm TravisCI automatically updated githubio with the new docs.
* when everything on main and the docs on githubio are **perfect**
  1. do a github release tagged vMajor.Minor.Patch to match the Major.Minor.Patch string in _version.txt. The release will auto update the tracking archive on zenodo 
    https://doi.org/10.5281/zenodo.3960350
  2. do manual update of the zenodo data file archive and upload all the files in `/data/*.*` to the zenodo archive mkpy_data_examples 
      https://doi.org/10.5281/zenodo.3960356

