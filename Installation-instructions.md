instructions to build hypermine from source under windows 10

before you can build hypermine, you need to install a bunch of dependencies
 so the first build might take upwards of an hour including this set up time.

most of the following software have installers that prompt you at some stage
if you would like to set up your PATH. in every case indicate yes.
some installers, additionally may ask if they need to be accessed via the
command line. In such a case indicate yes.

download and install the following

1. download the git installer from https://git-scm.com/download/win and follow the installation and follow its prompts.

2. python (3.5+) from https://www.python.org/downloads/

3. cmake https://cmake.org/download/

4. get rustup https://www.rust-lang.org/tools/install and follow all prompts

5. build tools for visual studio 2019 https://visualstudio.microsoft.com/downloads/#build-tools-for-visual-studio-2019
5.1 the installation wizard offers a bunch of components but we only the C/C++ tools

4 Ninja https://github.com/ninja-build/ninja/releases
4.1 make a folder C:/Ninja and unzip the ninja executable there
4.2 you need to manually add this folder to your PATH
do this by right clickling on My Computer and navigating the dialogue
"Properties" > "Advanced" > "Environment Variables" > "Path"
and adding a new line with C:/Ninja

now you have everything you need to build hypermine (except the source code!)

download hypermine's source from github
open command prompt and run:
 
 `git clone https://github.com/Ralith/hypermine.git`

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