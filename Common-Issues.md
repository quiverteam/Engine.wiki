## Common Issues
This page will contain notes regarding common issues experienced while building or working on Quiver.

### Linker complains about not finding `KeyValuesSystem`, et al.
You need to link against vstdlib in the project you're compiling. tier1 uses some stuff from vstdlib iirc, thus any project in Source depends on vstdlib too.

### Linker complains about not finding `V_strncmp`, et al.
You need to link against tier0

### CMake tries to build Quiver in 64-bit mode even though I don't want it to
Delete your CMake cache and pass these parameters to CMake: `-DCMAKE_C_FLAGS=-m32 -DCMAKE_CXX_FLAGS=-m32`. It should automatically find and check the libraries you're linking against

### CMake is not updating the flags I pass to it (e.g. -DCMAKE_C_FLAGS=-m32 does nothing)
Delete your CMake cache and regenerate. You can do this by deleting your `build/` directory.

### CMake can't find OpenGL
Install `libgl1` on your system and it should work. Packages are a bit tricky, so you can google which package provides the opengl lib, etc.

### GenerateProjects.bat says it can't find qpc!
Run `git submodule init && git submodule update` to get all the required dependencies

### The batch script used to build shaders says "Perl is not recognized as an internal or external command..."
Make sure to install Perl before running the script. I personally use strawberry perl (when I'm using Windows that is)
