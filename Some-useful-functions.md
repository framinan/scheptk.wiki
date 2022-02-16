# Introduction

`scheptk.util` contains a number of functions that are useful to develop scheduling models. While some of these functions are intended to be used internally by `scheptk`, some of them can be useful to build algorithms. 

# Sorting functions

* `sorted_index_asc(list)` returns a list containing the ordered (ascending order) indices of the elements in `list`. The following code:

```
from scheptk.util import sorted_index_asc

processing_times = [10,69,5,28,12]
jobs_SPT_order = sorted_index_asc(processing_times)
print(jobs_SPT_order)
```

produces the output `[2, 0, 4, 3, 1]`

* `sorted_index_desc(list)` returns a list containing the ordered (descending order) indices of the elements in `list`. The following code:

```
from scheptk.util import sorted_index_desc

processing_times = [10,69,5,28,12]
jobs_LPT_order = sorted_index_desc(processing_times)
print(jobs_LPT_order)
```

produces the output `[1, 3, 4, 0, 2]`


* `sorted_value_asc(list)` returns a list containing the ordered (ascending order) elements in `list`. The following code:

```
from scheptk.util import sorted_value_asc

processing_times = [10,69,5,28,12]
ordered_processing_times = sorted_value_asc(processing_times)
print(ordered_processing_times)
```

produces the output `[5, 10, 12, 28, 69]`


* `sorted_value_desc(list)` returns a list containing the ordered (descending order) elements in `list`. The following code:

```
from scheptk.util import sorted_value_desc

processing_times = [10,69,5,28,12]
ordered_processing_times = sorted_value_desc(processing_times)
print(ordered_processing_times)
```

produces the output `[69, 28, 12, 10, 5]`
