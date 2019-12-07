# Conway's Game of Life in CUDA
Game of life is ubiquitous among computer science students. The complexity of patterns that can form is particularly interesting. The idea of the game came from this class and gaining the understanding of CUDA’s strengths are. Partly also being inspired by the earlier assignments of an ant colony and thermal map.
## Rules
There are two states of a cell - dead or alive. It is determined by the following rules - 
1. Any cell with two or fewer neighbours alive will be marked dead due to underpopulation.
2. Any cell with two or three neighbours alive will live on to the next generation.
3. Any cell with more than three neighbours alive will be marked dead due to overpopulation.
4. Any dead cell with three neighbours alive will become alive as if by reproduction.

