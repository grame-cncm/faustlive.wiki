Release guidelines
-----------------------

### Libraries 

- be sure to merge latest version of the Faust libraries

### Documentation 

- update the` Documentation/faust-quick-reference.pdf` to match included Faust version

### Preparing

- a release is prepared from the master branch
- use the `version` tool to raise version number
- the 'APP_VERSION' flag in `Build/CMakeLists.txt` has to be raised with each release to create a new FaustLive-CurrentSession-XX cache folder
- update [changelog.txt](https://github.com/grame-cncm/faustlive/blob/master/changelog.txt) file
- [create a tag](https://git-scm.com/book/en/v2/Git-Basics-Tagging) (like **2.5.6-rc1**) each time needed, and use the **2.5.6** tag for the final version 

### Building packages (before may 2023)

- on macOS, use `Build/make`
- on Windows (using Parallels VM):

> be sure to synchronise the submodules (using "Submodule update" when synchronising with Tortoise Git).

> suppress old Faust release
> install the Faust release (for all users)
> in command menu: Invite de commande 2017 « VS natif X64 » (see [case 2](https://fr.minotauromaquia.com/blog/command-prompt/2018-05-06-3-ways-to-open-the-command-prompt-in-windows.html))

>  in Build folder use `Make.bat package win64 2017`

### Building packages (since may 2023)

- the Windows release is now built using the [all.yml](https://github.com/grame-cncm/faustlive/blob/master/.github/workflows/all.yml) GitHub action. The `FAUSTLIVE_VERSION` variable has to be updated, the links to access LLVM and Faust binaries packages will have to be adjusted.
- since it is not yet codesigned/notarized, a x86-64 macOS version has to be manually built using `make package`, to be used with Rosetta on Apple Silicon. 
- the `Build/CMakeLists.txt`file has to be edited for compilation on Intel 10.13:

```
 if(APPLE)
-       set (OSXTARGET 11)
+       set (OSXTARGET 10.11)
        set (CMAKE_C++_FLAGS -mmacosx-version-min=${OSXTARGET})
        set (CMAKE_LDFLAGS -mmacosx-version-min=${OSXTARGET})
```
- and the `FaustLive-x.y.z.tar.gz` file has to be manually built (using `make dist`) and uploaded.