# r.sun.distributed

* * *

## NAME<a name="NAME"></a>

r.sun.distributed − Distributed Solar Insolation Model Generator

## SYNOPSIS<a name="SYNOPSIS"></a>

**r.sun.distributed** [DEM] [options]

## DESCRIPTION<a name="DESCRIPTION"></a>

**r.sun.distributed** creates Solar Insolation Models - specifcally Global Insolation and Insolation Time models for the given DEM. It uses WorkQueue(CCTools) to distributed tasks across many nodes.

## OPTIONS<a name="OPTIONS"></a>

**-d, --days** Specify individual days to create models of (Default: Full Year)

**-D, --directory** Specify output directory (Default: ./DEM_Name)

**-n, --name** Specify name of WorkQueue project

## NOTES<a name="NOTES"></a>

**r.sun.distributed** uses port 9101, so this port must be open and publically accessable

* * *