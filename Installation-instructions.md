## Instructions to build hypermine from source under windows 10

before you can build hypermine, you need to install a bunch of dependencies
 so the first build might take an hour+ including this set up time.

most of the following software have installers that prompt you at some stage
if you would like to set up your PATH. in every case indicate yes.
some installers, additionally may ask if they need to be accessed via the
command line. In such a case indicate yes.

download and install the following

* download the git installer from https://git-scm.com/download/win and follow the installation and follow its prompts.
  * Also download git-lfs, which is intended for managing large non-text files in a repository. Git and git-lfs are two separate installs and they are both necessary.

* python (3.5+) from https://www.python.org/downloads/

* cmake https://cmake.org/download/

* get rustup https://www.rust-lang.org/tools/install and follow all prompts

* build tools for visual studio 2019 https://visualstudio.microsoft.com/downloads/#build-tools-for-visual-studio-2019
  * the installation wizard offers a bunch of components but we only the C/C++ tools

* Ninja https://github.com/ninja-build/ninja/releases

  * make a folder C:/Ninja and unzip the ninja executable there

  * you need to manually add this folder to your PATH environment variable. 
do this by right clickling on My Computer and navigating the dialogue
"Properties" > "Advanced" > "Environment Variables" > "Path"
and adding a new line with C:/Ninja

now you have everything you need to build hypermine (except the source code!)

download hypermine's source from github

open command prompt and run:
 
 `git clone https://github.com/Ralith/hypermine.git`

Then run:

 `git lfs pull`

to build:
1. open command prompt
2. `cd hypermine`
3. `cargo run --bin client --release`


if you want to build Cedric's dev branches you will have to add his repo (run the following command only once)
 `git remote add ced https://github.com/cedric-h/hypermine`

then do:

`git fetch`

`git checkout branch-name-here`

then you can recompile by running
`cargo run --bin client --release`

### Troubleshooting for Windows 10

If you type a command in the command prompt and it says `'[Name of command]' is not recognized as an internal or external command, operable program, or batch file.`. this probably means that one of the tools like git, git-lfs, or cargo did not get installed, or if they got installed, the folder that they are installed in was not added to the PATH environment variable. 

An environment variable is a configuration setting whose value is set by the operating system rather than in the scope of a single program. The PATH environment variable is a record of which folders that tools like the command line should look for programs in. It consists of a bunch of paths to various folders, separated by semicolons. Generally when modifying the PATH, you want to append new paths after the existing set of paths. You can type `set path` in the command prompt to see what the current value of the variable is.