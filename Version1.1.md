# Version 1.1

> Pushed Feb 28th

#### Performance
| Benchmarks |    TWL     |    TOF     |RUNTIME(usr)|RUNTIME(sys)|RUNTIME(tot)|
| :--------: | :--------: | :--------: | :--------: | :--------: | :--------: |
| adaptec1   | 7083052    | 2867373    |  2.10 s    |   2.08 s   |   4.19 s   |
| adaptec2   | 6383425    | 773881     |  2.30 s    |   2.34 s   |   4.65 s   |
| adaptec3   | 19995728   | 6070051    |  4.93 s    |   4.31 s   |   9.25 s   |

#### Description

1. Implemented RMST based solution
2. Implemented Union Find Engine

#### Added

1. `startRMST`: Return a new RMST solver to solve one net on the  RoutingInst rst
2. `endRMST`: Release the memory allocated.
3. `solveRMST`: solve the network routing problem with Minimum Spanning Tree.

#### Changed

1. `distance`: change the passing parameter from `Point *` to `Point`.
2. `lSegment`: change the passing parameter from `Point *` to `Point`.
3. `solveRouting`: use new routing function `solveRMST` to solve the network.

#### Removed