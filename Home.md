# Conway's Game of Life in CUDA
Game of life is ubiquitous among computer science students. The complexity of patterns that can form is particularly interesting. The application of our project is mainly educational, because Game of Life is so well understood by other student's a clear implementation in CUDA can help someone learn CUDA by avoiding unnecessary complexity, understanding the benefits of parallelization, and being rewarded with an interesting display. We thought Conway's Game of Life was worth studying because of how well it could benefit from parallelization. Creating a serial implementation is relatively simple and its computational complexity is as well only requiring 4 rules to be applied across a grid. Its time and space complexity are tied together, both requiring traversal of the entire grid O(m x n).  
For the project, we accomplished an implementation of Conway's Game of Life in CUDA with a live display of each cycle. We used texture memory and had each cell's computation was done by an associated thread. A very extensive research project of Conway's Game of Life and CUDA was also done at http://www.marekfiser.com/Projects/Conways-Game-of-Life-on-GPU-using-CUDA. The researcher went into great detail in finding out how to best take advantage and implement the game with CUDA. 

## Rules
There are two states of a cell - dead or alive. It is determined by the following rules - 
1. Any live cell with two or three neighbors survives.  
2. Any dead cell with three live neighbors becomes a live cell.  
3. All other live cells die in the next generation. Similarly, all other dead cells stay dead.  

