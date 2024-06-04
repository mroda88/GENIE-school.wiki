Welcome to the GENIE-school wiki!

How to install GENIE is well documented on the [official genie website](https://hep.ph.liv.ac.uk/~costasa/genie/get_started.html) and on the [manual](https://genie-docdb.pp.rl.ac.uk/cgi-bin/ShowDocument?docid=2). 
Still, it can be a bit tedious, especially if you are not using a linux machine. 

There are a number of ways to have a working GENIE installation. 
The easiest way is for you to work on a machine with access to cvmfs. 
If you have a CERN or Fermilab account, you definitely have access to such machines. 
In that case simply following the instructions in [this wiki](https://github.com/mroda88/GENIE-school/wiki/Installing-GENIE-using-cvmfs).

# Installing on your own machine
If you are planning to install GENIE on your own machine, here is some guidance.
If you have a linux machine, please refer to the [official genie website](https://hep.ph.liv.ac.uk/~costasa/genie/get_started.html).

## Installing on Windows
Windows now offer the possibility to run a Linux environment based on Ubuntu.   
The steps to perform in order to install the Windows Subsystem for Linux (WSL) are described [here](https://github.com/giacomini/ebernburg2024/blob/main/guides/windows.md).  
Then, open a WSL shell on your Windows machine and follow the instruction to install GENIE for Linux. 

## Installing on Linux
Before installing GENIE you need to install some libraries:
* PHYTIA6
* LHAPDF
* log4cpp
* ROOT
* libxml2
* GNU Scientific Library (GSL)

Check if a library is already installed:

`ldconfig -p | grep LIBRARY`

or:

`dnf list installed | grep LIBRARY`

Download GENIE:

`git clone https://github.com/GENIE-MC/Generator.git`


### PYTHIA6
Use pre-made script in GENIE to install PHYTIA6

`source Generator/src/scripts/build/ext/build_pythia6.sh`

If there are some errors about Fortran77 missing:

`sudo apt install gfortran`

or:

`sudo dnf install gcc-gfortran`

### LHAPDF6
Download source:

`wget https://lhapdf.hepforge.org/downloads/?f=LHAPDF-6.5.4.tar.gz -O LHAPDF-6.5.4.tar.gz`

Install:

```
tar xf LHAPDF-6.5.4.tar.gz
cd LHAPDF-6.5.4
./configure --prefix=/path/for/installation
make
make install
```

If python library cannot be found, you probably need to install python development version (Ubuntu):

```
sudo apt-get update
sudo apt-get install python3-dev
sudo apt install python-is-python3
```

or (Almalinux):
```
sudo dnf update
sudo dnf install python3-devel
```

### log4cpp
Install requirements (Ubuntu):

```
sudo apt update
sudo apt install build-essential -y
sudo apt install cmake g++ git -y
```

or (Almalinux):

```
sudo dnf groupinstall "Development Tools" -y
sudo dnf install cmake gcc-c++ git -y
```

Then:

```
git clone https://github.com/orocos-toolchain/log4cpp.git
cd log4cpp
mkdir build
cd build
cmake ..
make
sudo make install
```

(Optional) Check installation:

```
ls /usr/local/lib | grep log4cpp
ls /usr/local/include/log4cppg
```

### ROOT (with PHYTIA enabled)
$PYTHIA6_DIR is the v6_428 directory created by build_pythia6.sh

```
git clone https://github.com/root-project/root.git
cd root
git checkout v6-30-00-patches
mkdir build
cd build
cmake ../ \
  -DPYTHIA6_DIR=$PYTHIA6_DIR \
  -Dpythia6=ON \
  -Dmathmore=ON \
  -DCMAKE_INSTALL_PREFIX=../install
  
make -j$(nproc)
make install
source ../install/bin/thisroot.sh
```

### libxml2
`sudo apt install libxml2-dev -y`

### GNU Scientific Library (GSL)
`sudo apt install libgsl-dev -y`

### GENIE

**Once every required library is installed:** (replace /home/user/ with your directory and check where you libraries are located)

```bash
export GENIE=/home/user/GENIE/Generator
export LHAPDF=/home/user/GENIE/LHAPDF-6.5.4
export PATH=$LHAPDF/bin:$PATH
export LD_LIBRARY_PATH=$LHAPDF/lib:$LD_LIBRARY_PATH
export LHAPDF_DATA_PATH=$LHAPDF/share/LHAPDF
export LD_LIBRARY_PATH=/home/user/GENIE/LHAPDF-6.5.4/installation/lib:$LD_LIBRARY_PATH
export LD_LIBRARY_PATH=/home/user/GENIE/PYTHIA_v6_428/lib:$LD_LIBRARY_PATH
export LD_LIBRARY_PATH=/usr/local/lib:$LD_LIBRARY_PATH
export GENIE_INSTALL_DIR=/home/user/GENIE/Generator/installation/
export LD_LIBRARY_PATH=$GENIE_INSTALL_DIR/lib:$LD_LIBRARY_PATH
cd $GENIE
./configure \
  --prefix=/home/user/GENIE_test/Generator/installation/ \
  --disable-lhapdf5 \
  --enable-lhapdf6 \
  --enable-test \
  --enable-t2k \
  --enable-fnal \
  --enable-atmo \
  --enable-nucleon-decay \
  --with-pythia6-lib=/home/user/GENIE_test/PYTHIA_v6_428/lib/ \
  --with-lhapdf6-inc=/home/user/GENIE_test/LHAPDF-6.5.4/include/ \
  --with-lhapdf6-lib=/home/user/GENIE_test/LHAPDF-6.5.4/installation/lib/ \
  --with-libxml2-inc=/usr/include/libxml2/ \
  --with-libxml2-lib=/usr/lib/ \
  --with-log4cpp-inc=/usr/local/include/log4cpp/ \
  --with-log4cpp-lib=/usr/local/lib/ \

gmake

gmake install
```
Please note that block where you specify the library and include directories (last part of the configure script) is optional as the library location should be discovered automatically by the configure script. 

You can test the installation with (it will take hours to complete, just check that it is launched correctly):

```
cd Generator/installation/bin
./gmkspl -p 14,-14 -t 1000260560 -n 1 -e 20
```



## Docker installation
Last but not, least, there is the possibility to have a docker installation. 
While this offer less flexibility and control, this is probably ok for the scope of the school. 