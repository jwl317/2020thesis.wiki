# Reference [3] Xu, Yixin, et al GeoPrune Efficiently Matching Trips in Ride-sharing Through Geometric Properties-2020

## Specialty
- represent time constraints (eg. waiting time and detour time) of trip requests **using circles and ellipses**, which can be computed and updated efficiently
- index circles and ellipses using efficient data structures such as **R-trees** (To find out more about R-trees, read [R-trees](http://www.jidum.com/jidums/view.do?jidumId=159).)
- experiments show that Geoprune reduces the number of vehicle candidates in nearly all cases by **an order of magnitude**, which means less competition among the candidates
- reduce update cost by **two to three orders of magnitude**

## Running time of GeoPrune

_O(sqrt(|S||C|) + |S||C| log(|S||C|))_
> |S|: maximum number of stops of the vehicle schedules
> |C|: number of vehicles

## Time for updating the states for a newly assigned trip request
_O(|S|(log(|S||C|))^2)_

## Time to update for moving vehicles in every time slot
_O(|S|log(|S||C|)+ |C|(log|C|)^2)_



## Prune-and-select scheme to find matches for trip requests
1. Pruning stage:
> 1) filter out vehicles like the ones that are too far away

> 2) update any information needed for future pruning

2. Selection stage: select the optimal vehicle among the rest of vehicles and add the new trip requests to their routes

The computation time of selection stage largely depends on pruning stage since it requires checks on all the remaining vehicles. So, the ******pruning stage is crucial****** part since it affects both efficiency of the selection stage and the overall matching efficiency.

## Goal of GeoPrune
* find vehicles that satisfy the service constraints of trip requests rather than any particular optimization goal
* time constraint: 
> 1. latest pickup time of r_i

> 2. latest arrival times of r_i

* check all constraints of new trip request and currently served requests => challenging algorithm efficiency
* real-time dynamic ride-sharing setting에 적합한 ellipse idea로서 every vehicle use a single ellipse to cover its entire route 보다는 **use multiple ellipses to tightly bound the pruning area of a vehicle**

## Basis of GeoPrune

Check Figure 1.

Vehicle _c_ can visit a point _p_ on its way to _e_ only if satisfy
_dist(s,p)/vmax_ + __dist(p, e)/vmax__ ≤ _t1_

Check Table 1. Frequently Used Symbols

## Vehicle schedule

### Trip schedule recorder
arr[k] : earliest estimated arrival time to stop _p_k_

ddl[k] : latest arrival time at stop _p_k_

slk[] : slack time


_slk[k] = min{ddl[i] − arr[i]}, i = k, ...,m._

_slk[k] = min{(ddl[k] − arr[k]),slk[k + 1]}_

The maximum allowed travel time between _(p_k−1, p_k)_ is _arr[k] − arr[k − 1] + slk[k]_.

### Valid trip schedule

> 1.  Point order constraint: must visit _r_j.s_ before _r_j.e_ for any trip _r_j_ assigned to vehicle _c_i_.

> 2.  Time constraint: _r_j_ must be picked up before _r_j.lp_
 and be dropped off by _r_j.ld_.

> 3.  Capacity constraint: the number of passengers must be within the vehicle capacity.

## Pruning Rules

Check Figure 5.

1) Insert-insert
2) Insert-append
3) Append-append

## GeoPrune Algorithm

Algorithm 1. Pruning.

Algorithm 2. Match update.

Algorithm 3. Move update.

Summarized in ppt slides.
