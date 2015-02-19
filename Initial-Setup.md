# Getting Started

##System Requirements
To use Sol you must have access to a computer system with a public facing ip.  The master node must have port 9101 open so that worker nodes can connect to it.  We highly recommend having access to a HPC System to most effectively use Sol.  Currently, the only HPC system tested has be the <a href="http://uits.arizona.edu/research-computing/hpc-services">University of Arizona HPC Systems</a>.  However go to [[HPC Systems]] for more information on using common HPC Systems.

##Software Requirements

###Master Node
* CCTools (Release Candidate 4.3az)
* Python 2.7

##Worker Node
* GRASS (Testing with 6.4.4)
  * GDAL (1.11.1)
    * Proj_4 (4.8.0)
    * NetCDF4 (4.3.2)
      * ZLib (1.2.8)
      * HDF5 (1.8.9)
  *Geos (3.4.2)
  * GDAL_GRASS Plugin (1.4.3)
* CCTools (Release Candidate 4.3az)
* bash