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
Windows now offer the possibility of a linux-like interface based on Ubuntu. 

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

**Once every required library is installed:** (replace /home/user/ with your directory and check where you libraries are located)

```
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
  --disable-profiler \
  --disable-validation-tools \
  --disable-cernlib \
  --enable-lhapdf6 \
  --enable-flux-drivers \
  --enable-geom-drivers \
  --disable-doxygen \
  --enable-test \
  --enable-mueloss \
  --enable-dylibversion \
  --enable-t2k \
  --enable-fnal \
  --enable-atmo \
  --enable-nucleon-decay \
  --disable-masterclass \
  --disable-debug \
  --with-optimiz-level=O2 \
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

## Docker installation
Last but not, least, there is the possibility to have a docker installation. 
While this offer less flexibility and control, this is probably ok for the scope of the school. 