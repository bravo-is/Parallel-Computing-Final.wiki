# Conway's Game of Life in CUDA
Game of life is ubiquitous among computer science students. The complexity of patterns that can form is particularly interesting. The idea of the game came from this class and gaining the understanding of CUDA’s strengths are. Partly also being inspired by the earlier assignments of an ant colony and thermal map.
## Rules
There are two states of a cell - dead or alive. It is determined by the following rules - 
1. Any live cell with two or three neighbors survives.  
2. Any dead cell with three live neighbors becomes a live cell.  
3. All other live cells die in the next generation. Similarly, all other dead cells stay dead.  

