# Version 1.2

> Pushed Mar 6th

#### Performance
| Benchmarks |    TWL     |    TOF     |RUNTIME(usr)|RUNTIME(sys)|RUNTIME(tot)|
| :--------: | :--------: | :--------: | :--------: | :--------: | :--------: |
| adaptec1   | 3448557    | 567050     |  0.620 s   |   1.780 s  |   2.562 s  |
| adaptec2   | 3245666    | 198291     |  0.704 s   |   1.984 s  |   2.866 s  |
| adaptec3   | 9458759    | 1197933    |  1.212 s   |   3.904 s  |   5.428 s  |

#### Description

1. Implemented Segmentation Tree to maintain the cost function
2. Implemented Discretion hGrid.

#### Added

1. `hGrid`: a class to maintain the discrete points
2. `SegmentTree`: a class to maintain the sum of value over a certain segment.
3. `solveRMST`: solve the network routing problem with Minimum Spanning Tree.

#### Changed

1. `solveRMST`: Use hGrid and SegmentTree in the original solver.

#### Removed