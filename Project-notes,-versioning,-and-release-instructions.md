Notes.

This project contains jupyter notebook docs and many large sample data files (10s of MBs). The docs and data files are generated programmatically on the local server via the Makefiles. The data files are too large for github, so this repo only contains the project source code, notebooks, and sphinx/nbsphinx generated html docs. The sample data files are housed separately in a Zenodo archive.

Zenodo archives. There are two Zenodo archives for this project. One archive tracks this github repo and auto-updates on each github release. The second archive has the sample data files which are manually uploaded following a github release.

GitHub repository. The current release branch is "main". The solid next steps and work in progress that runs ahead of main between releases is on branch "dev". New work for source and docs is done on a local working branch not named dev or main.

Semantic versioning. The single-source semantic version string Major.Minor.Patch for the project is in _version.txt and manually updated prior to the tagged github release. When the main branch _version.txt is M.N.P, the dev branch _version.txt should be M.N.P+1 patch increment (usually, or rarely, a minor or major increment).

Releasing. When ready, the local working branch is pushed to github and pulled into **dev** for testing and review. When everything checks out, dev is pulled into main which deploy the docs to githubio. When everything checks out on main, a new tagged vMajor.Minor.Patch version is released. The tagged release triggers TravisCI to (re-)deploy the stable release docs to gh-pages and the Zenodo repository tracking archive auto-updates. The corresponding data files for the release are manually uploaded to the sibling Zenodo data file archive as a new version.



Development and release instructions. 

**Warning: Tagged releases are relatively rare and done with care. Zenodo is an archive, uploads are permanent. Once uploaded, always uploaded. Every tagged github release triggers an upload to Zenodo which means any glitchy and bobbled releases will be logged for eternity. The dev branch exists to make sure things are good before pulling into main. The manual tagged release plan exists to make sure things are good on main before uploading to Zenodo.**


On a local working branch other than main or dev
* check the _version.txt file and semantically bump the version string relative to the **latest github tagged release**.
* in the local project root dir run `make all` and verify that the sample data files in `data/` updated correctly and open the local `docs/build/html/index.html` in a browser and inspect all the sphinx-generated html pages to verify that they are error-free.
* push the working branch to github 

On github/eeg-workshops/mkpy_data_examples
* check that the new work made it past .gitignore and doesn't have extraneous junk.
* pull the working branch to dev and confirm TravisCI passes.
* pull dev into main
* confirm TravisCI automatically updated githubio with the new docs.
* when everything on main and the docs on githubio and the local sample data files are **perfect** do a github release tagged vMajor.Minor.Patch to match the Major.Minor.Patch string in _version.txt. The release will auto update the tracking archive on zenodo https://doi.org/10.5281/zenodo.3960350

On the Zenodo archive for the sample data files [mkpy_data_examples](https://doi.org/10.5281/zenodo.3960356)

* create a new version, delete the previous files, upload all the files in the local `data/*.*`, update the metadata and submit the new version.

