# PVR - Production Volume Rendering

## Building PVR on OS X



## Building PVR on Linux

These instructions were written using a default install of Ubuntu 12.04 LTS.

### Prep
* sudo apt-get install cmake scons g++-multilib libboost-all-dev libilmbase-dev libopenexr-dev libpng12-dev libjpeg-dev libtiff4-dev
* Download [HDF5](http://www.hdfgroup.org/ftp/HDF5/current/src/hdf5-1.8.9.tar.gz)
* Download [Field3D](https://github.com/imageworks/Field3D/zipball/master)
* Download [OpenImageIO](https://github.com/OpenImageIO/oiio/zipball/master)
* Download [PVR](https://github.com/pvrbook/pvr/zipball/master)

### HDF5
* cd to the unpacked hdf5 directory
* make install
* sudo cp hdf5/include/* /usr/local/include/
* sudo cp hdf5/lib/* /usr/local/lib/

### Field 3D
* cd to the unpacked Field3D directory
* sudo gedit /usr/include/OpenEXR/ImathRoots.h
 * Change \<ImathMath.h\> to "ImathMath.h" [Issue #13](https://github.com/imageworks/Field3D/issues/13)
* scons do64=1
* sudo cp -R install/linux2/m64/release/include/* /usr/local/include/
* sudo cp install/linux2/m64/release/lib/* /usr/local/lib/

### OpenImageIO
* cd to the unpacked OIIO directory
* make USE_FILED3D=0
* sudo cp -R dist/linux64/include/* /usr/local/include
* sudo cp dist/linux64/lib/* /usr/local/lib

### PVR
#### Build GPD
* cd to the unpacked pvr directory
* cd libpvr/external
* scons

#### Build PVR
* cd libpvr dir
* We need to install [python2.6](http://askubuntu.com/questions/125342/how-can-i-install-python-2-6-on-12-04)
 * sudo add-apt-repository ppa:fkrull/deadsnakes
 * sudo apt-get update
 * sudo apt-get install python2.6 python2.6-dev
* export PVR_PYTHON_PATH=~/pythonLibs 
* scons pyinstall

