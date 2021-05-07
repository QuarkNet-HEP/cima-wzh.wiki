datafile    10.4, 10.8, 25.5
datagroup   (5,10,25,50,100)
dataset      (



A datagroup contains datasets.  Datasets are numbered from 1 to the value of the datagroup.

A datagroup '5', for example, contains five datasets (1,2,3,4,5).  A datagroup'25' contains 25 datasets (1,2,...,24,25)

A datafile is a specific datagroup.  It is indexed by its datagroup index and dataset index: datafile = 'datagroup'.'dataset'.
For instance, the 5 datasets within a '5' datagroup will be referred to as (5.1, 5.2, 5.3, 5.4, 5.5).

A datafile corresponds to one of the underlying `.ig` data files, each of which represents 100 CMS particle collision events.  An event's *event number* is its ordering within the datafile, given by an integer between 1 and 100.

Each of these events is referred to by an *event index* constructed as

One datafile is assigned to a given Location.

