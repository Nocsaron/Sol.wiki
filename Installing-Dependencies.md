We **highly** recommend using a package manager to install all required packages, except CCTools.  In particular GRASS has many dependencies and installing from source can be a headache.  However, if you do not have permissions to do so, here are guides how to install to your home directory. (Note: These guides are for the general case.  You may need to install more dependencies or link to packages.)

* [CCTools](#cctools)
* [HDF5](#hdf5)
* [ZLib](#zlib)
* [NetCDF4](#netcdf4)
* [Proj_4](#proj_4)
* [Geos](#geos)
* [GDAL_Grass Plugin](#gdal_grass-plugin)
* [Grass](#grass)

## CCTools
1. Download the source code from <a href="http://ccl.cse.nd.edu/software/downloadfiles.php"CCL Page</a>
  * Currently you must use <a href="http://ccl.cse.nd.edu/software/files/cctools-4.3az-source.tar.gz">Release Candidate 4.3az</a> as it has a fix to a bug which breaks Sol.
2. Extract the source.
3. Run `./configure`
4. Make sure everything is in order. Particularly python2.7 support.
5. Compile `make; make install;`
6. Include the cctools folder in your path and pythonpath
  * `export PATH=${PATH}:${HOME}/cctools/bin`
  * `export PYTHONPATH=${PYTHONPATH}:${HOME}/cctools/lib/python2.7/site-packages`
## ZLib
1. Download source
  * `wget ftp://ftp.unidata.ucar.edu/pub/netcdf/netcdf-4/zlib-1.2.8.tar.gz`
2. Unpack and configure
  * `./configure --prefix=$HOME`
3. Compile and Install
  * `make check install`

## HDF5
0. Make sure you've installed ZLib
1. Download source 
  * `wget ftp://ftp.unidata.ucar.edu/pub/netcdf/netcdf-4/hdf5-1.8.9.tar.gz`
2. Unpack and configure - with the correct path to zlib
  * `./configure --with-zlib=$HOME --prefix=$HOME`
3. Compile and Install
  * `make check install`

## NetCDF4
1. Check that ZLib and HDF5 have been installed
2. Download source
  * `wget ftp://ftp.unidata.ucar.edu/pub/netcdf/netcdf-4.3.2.tar.gz`
3. Configure with compiler flag necessary to find headers and libraries
  * `CPPFLAGS=-I${HOME}/include LDFLAGS=-L${HOME}/lib ./configure --prefix=$HOME`
4. Compile and Install
  * `make check install`

## Proj_4
1. Download proj4 and proj-4 datum grid sources
  * `wget http://download.osgeo.org/proj/proj-4.8.0.tar.gz`
  * `wget http://download.osgeo.org/proj/proj-datumgrid-1.5.tar.gz`
2.  Now here you must extract the dataum grids into the proj-4 source correctly:
  * `tar xzf proj-4.8.0.tar.gz`
  * `cd proj-4.8.0/nad`
  * `tar xzf ../../proj-datumgrid-1.5.tar.gz`
  * `cd ..`
3. Configure
  * `./configure --prefix=$HOME`
4. Compile and Install
  * `make; make install;`

## Geos
## GDAL_Grass Plugin
## Grass