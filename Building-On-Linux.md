# What You'll Need
In order to build Quiver on Linux you will need the steam-runtime, which will provide the necessary tools for building Quiver. In the future, Quiver will be updated to use a newer version of GCC, and thus these instructions will be obsolete. However, for now, you will need the GCC 4.8 toolchain the steam runtime installs.
In addition, you'll need to install gperf for libtcmalloc_minimal.

# Commands To Install Steam Runtime
```bash
cd /
sudo mkdir valve
cd valve
sudo wget http://media.steampowered.com/client/runtime/steam-runtime-sdk_latest.tar.xz
sudo tar xvf steam-runtime-sdk_latest.tar.xz
sudo mv steam-runtime-sdk_2013-09-05 steam-runtime
sudo chown <USER> * -R
cd steam-runtime
./setup.sh
```
Now set the arch as i386, and select yes for the remaining question prompts.

# Installing GPerf
For Debian-based systems run the following to install gperftools:
```bash
sudo apt install gperf:i386
```
If you're using an arch-based distro, install gperftools using this:
```bash
sudo pacman -Sy gperftools
```
However, for arch-based systems you might need to use the AUR to install gperftools 32-bit (as source only runs on 32-bit for now).

# Generating Project Files (With VPC)
Project files can be generated using `CreatePosixProjects.sh` in the root source directory. By default, VPC creates codelite projects and makefiles, but we provide another script `CreateVSCodeProjects.sh` which will generate VS Code workspace files for all VPC projects. 
Note: This script depends on the project makefiles actually existing, so run `CreatePosixProjects.sh` before `CreateVSCodeProjects.sh`

# Generating Project Files and Building with CMake
Configuring with CMake is a bit more difficult since you need to do it manually.
The standard convention is to create a directory named build where you will invoke CMake from. Run the following commands from Quiver/src
```bash
mkdir build && cd build
```
To build for 32-bit platforms, you'll need to provide CMake with two arguments, `-DCMAKE_C_FLAGS=-m32` `-DCMAKE_CXX_FLAGS=-m32`. This will tell CMake to build Quiver for 32-bit platforms. If you configure the project without those flags and want to reconfigure with them, you need to completely remove the build directory and start over. Here's an example of how to configure the project for a 32-bit build:
```bash
cmake ../ -DCMAKE_C_FLAGS=-m32 -DCMAKE_CXX_FLAGS=-m32
```
Now you can build the engine. To speed it up, pass the -j command with the number of jobs you'd like to build the engine with.
```bash
make -j4 install
```

## That's all!
