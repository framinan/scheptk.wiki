# Introduction


# Single Machine

## Atrributes

Some of the attributes are mandatory and produce an error if not found when loading the instance file. Others are optional, but they may produce errors in some cases if missing (e.g. if due dates are ommitted, then due-date related criteria cannot be computed).

* Mandatory:
> * `jobs` - number of jobs
> * `pt` - processing times (a list containing the processing time of each job)
* Optional:
> * `w` - weights. The weight of each job. If not specified, they are assumed to be 1.0
> * `r` - release dates. The earliest starting time of each job. If not specified, they are assumed to be 0
> * `dd` - due dates. The due date of each job. If not specified, they are assumed to be infinite



A typical instance is the following:

```
[PT=2,10,1,1]
[DD=11,13,13,14]
[W=2.0,1,1,2]
[R=0,0,0,0]
[JOBS=4]

```




# Parallel Machines