# Version 1.0

> Pushed Feb 28th

#### Performance
| Benchmarks |    TWL     |    TOF     |RUNTIME(usr)|RUNTIME(sys)|RUNTIME(tot)|
| :--------: | :--------: | :--------: | :--------: | :--------: | :--------: |
| adaptec1   | 5461421    | 1657741    |  1.06 s    |   1.93 s   |   2.99 s   |
| adaptec2   | 5169015    | 466521     |  1.19 s    |   2.08 s   |   3.28 s   |
| adaptec3   | 14946703   | 3143019    |  2.21 s    |   3.89 s   |   6.11 s   |

#### Description

1. Implemented basic function
2. Passed evaluating program

#### Added

1. `toPoint`: given the index of edge, return two points.
2. `toEdge`: given two points, return the index of the edge.
3. `lSegment`: create an L-shape route between two pins.
4. `distance`: measure the Manhattan distance between two points.

#### Changed

1. `readBenchmark`: add the implementation of reading nets from a file
2. `writeOutput`: add the implementation of writing routes to a file
3. `release`: add the implementation of releasing the allocated memory
4. `solveRouting`: add the implementation of solving the routes

#### Removed