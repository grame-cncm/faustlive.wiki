Release guidelines
-----------------------

- a release is prepared from the dev branch

- be sure to merge latest version of the Faust libraries

- update the` Documentation/faust-quick-reference.pdf` to match included Faust version

- the 'APP_VERSION' flag in `Build/CMakeLists.txt` has to be raised with each release to create a new FaustLive-CurrentSession-XX cache folder

- [create a tag](https://git-scm.com/book/en/v2/Git-Basics-Tagging) (like **2.5.6-rc1**) each time needed, and use the **2.5.6** tag for the final version 

- merge back on the master branch

### Preparing packages

- on macOS, use `Build/make`

- on Windows (using Parallels VM), use `Build/make`:

> suppress old Faust release

> install the Faust release (for all users)
