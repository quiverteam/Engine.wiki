# What You'll Need
In order to build Quiver on Linux you will need the steam-runtime, which will provide the necessary tools for building Quiver. In the future, Quiver will be updated to use a newer version of GCC, and thus these instructions will be obsolete. However, for now, you will need the GCC 4.8 toolchain the steam runtime installs.

# Commands To Install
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

## That's all!
