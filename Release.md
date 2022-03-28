Release guidelines
-----------------------

- A release is prepared from the dev branch

- Be sure to merge latest version of the Faust libraries

- Update the` Documentation/faust-quick-reference.pdf` to match included Faust version

- The 'APP_VERSION' flag in `Build/CMakeLists.txt` has to be raised with each release to create a new FaustLive-CurrentSession-XX cache folder

- [Create a tag](https://git-scm.com/book/en/v2/Git-Basics-Tagging) (like **2.5.6-rc1**) each time needed, and use the **2.5.6** tag for the final version 

- Merge back on the master branch