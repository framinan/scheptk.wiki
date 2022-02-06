# Introduction


# Single Machine

This class serves to model a single machine scheduling problem.

## Atrributes

Some of the attributes are mandatory and produce an error if not found when loading the instance file. Others are optional, but they may produce errors in some cases if missing (e.g. if due dates are ommitted, then due-date related criteria cannot be computed).

* Mandatory:
> * `jobs` - number of jobs
> * `pt` - processing times (a list containing the processing time of each job)
* Optional:
> * `w` - weights. The weight of each job. If not specified, they are assumed to be 1.0
> * `r` - release dates. The earliest starting time of each job. If not specified, they are assumed to be 0
> * `dd` - due dates. The due date of each job. If not specified, they are assumed to be infinite




## Instance

A typical instance is the following:

```
[PT=2,10,1,1]
[DD=11,13,13,14]
[W=2.0,1,1,2]
[R=0,0,0,0]
[JOBS=4]

```

## Solution encoding

A non-idle schedule for a single machine typically consists of providing an order (sequence) in which the jobs are processed in the machine, i.e.

```
solution = [3,2,0,1,4]
```


## Sample code






# Parallel Machines

This class serves to model a (identical) parallel machine scheduling problem. Each job has to be processed in one machine. This is the Gantt chart produced with the instance in the sample and the solution in the solution encoding section.

![Sample](https://github.com/framinan/scheptk/blob/main/documentation/images/parallel_sample.png)


## Atrributes

Some of the attributes are mandatory and produce an error if not found when loading the instance file. Others are optional, but they may produce errors in some cases if missing (e.g. if due dates are ommitted, then due-date related criteria cannot be computed).

* Mandatory:
> * `jobs` - number of jobs
> * `pt` - processing times (a list containing the processing time of each job), which is the same in all machines
* Optional:
> * `w` - weights. The weight of each job. If not specified, they are assumed to be 1.0
> * `r` - release dates. The earliest starting time of each job. If not specified, they are assumed to be 0
> * `dd` - due dates. The due date of each job. If not specified, they are assumed to be infinite

## Instance

A typical instance is the following:

```
[PT=2,10,4,5,7,9,1,8]
[JOBS=8]
[MACHINES=3]

```

## Solution encoding

There are several possibilites for encoding a solution. Perhaps the easiest is to provide an order (sequence) in which the jobs enter the system and assign the job to the machine according to the ECT (Earliest Completion Time) rule, i.e. the job is allocated to the machine that finishes first. Ties are broken according to the index of the machine, so machines with lower index have higher priority for the allocation.

```
solution = [1, 5, 6, 2, 3, 4, 7, 0]
```


## Sample code





# Flow Shop

This class serves to model the permutation flowshop scheduling problem. Each job has to be processed in all machines in the same order. This is the Gantt chart produced with the instance in the sample and the solution in the solution encoding section.

![Sample](https://github.com/framinan/scheptk/blob/main/documentation/images/flowshop_sample.png)


## Atrributes

Some of the attributes are mandatory and produce an error if not found when loading the instance file. Others are optional, but they may produce errors in some cases if missing (e.g. if due dates are ommitted, then due-date related criteria cannot be computed).

* Mandatory:
> * `jobs` - number of jobs
> * `pt` - processing times of each job on each machine. It is a list of lists, i.e. a list containing the processing times of all jobs on the machine, so `instance.pt[i][j]` indicates the processing times of job `j` on machine `i`.
* Optional:
> * `w` - weights. The weight of each job. If not specified, they are assumed to be 1.0
> * `r` - release dates. The earliest starting time of each job. If not specified, they are assumed to be 0
> * `dd` - due dates. The due date of each job. If not specified, they are assumed to be infinite

## Instance

A typical instance is the following:

```
[JOBS=5]
[MACHINES=4]
[PT=10,2,12,1,8;8,3,14,1,5;1,5,10,7,12;9,1,4,20,4]

```

## Solution encoding

There are several possibilites for encoding a solution. Perhaps the easiest is to provide an order (sequence) in which the jobs enter the system and assign the job to the machine according to the ECT (Earliest Completion Time) rule, i.e. the job is allocated to the machine that finishes first. Ties are broken according to the index of the machine, so machines with lower index have higher priority for the allocation.

```
solution = [0,1,4,3,2]
```


## Sample code




```
from scheptk.scheptk import FlowShop

instance = FlowShop("test_flowshop.txt")
sequence = [0,1,4,3,2]
instance.print_schedule(sequence)

makespan = instance.Cmax(sequence)
```