# r.eemt.distributed

* * *

## NAME<a name="NAME"></a>

r.eemt.distributed − Distributed Effective Energy to Mass Transfer Model Generator

## SYNOPSIS<a name="SYNOPSIS"></a>

**r.eemt.distributed** [DEM] [options]

## DESCRIPTION<a name="DESCRIPTION"></a>

**r.eemt.distributed** creates EEMT models for the given DEM and date range. It uses WorkQueue(CCTools) to distributed the create of Solar Insolation models across many nodes.

## OPTIONS<a name="OPTIONS"></a>

**-O** Specify the output directory

**-s, --start-year** Specify start year for model generation (Default: 1980)

**-e, --end-year** Specify end year for model generation (Default: 2012)

**-n, --name** Specify WorkQueue project name (Default: [USER]_EEMT)

**-p** Specify port for WorkQueue to run on (Default: 9125)

## EXAMPLES<a name="EXAMPLES"></a>

**Run Jemez_River for the year 2012, and store outputs on scratch disk**

r.eemt.distributed Jemez_River.tif -O /scratch/nrcallahan/eemt_jemez -s 2012 -e 2012

* * *