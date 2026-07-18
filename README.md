# Genetic Algorithm for a Function Optimization

The program implements a genetic algorithm for determining the maximum value of a mathematical function with two variables. The main idea is to simulate a process similar to biological evolution, in which multiple candidate solutions are generated, evaluated, and gradually improved over several generations.

At the beginning, the program generates an initial population consisting of random individuals. Each individual is represented by a 32-bit binary chromosome. The first 16 bits encode the value of x, while the following 16 bits encode the value of y. These binary strings are then converted into real values within the intervals specified in the requirements, namely x ∈ [-40, 30] and y ∈ [20, 50].

After generating the population, each individual is evaluated using the mathematical function provided in the assignment. The resulting value represents the individual's fitness, which measures the quality of the respective solution. The higher the fitness value, the better the individual is considered and the greater its chances of participating in reproduction.

Next, the algorithm applies mechanisms inspired by genetics and natural selection. The selection of individuals is performed using the roulette wheel selection method, where individuals with higher fitness values have a greater probability of being chosen as parents. After selection, the crossover operator is applied, combining the genetic information of two parents to produce new offspring. Subsequently, mutation is applied to the resulting chromosomes, randomly altering certain binary values to introduce genetic diversity and prevent the algorithm from becoming trapped in a local maximum.

The processes of evaluation, selection, crossover, and mutation are repeated for multiple generations. At each generation, the program saves the values of x, y, and fitness for each individual into a text file, separating the data using generation start and end markers. At the same time, the program continuously tracks the best individual found throughout the entire execution.

At the end, the program displays the best solution identified, meaning the values of x and y for which the function reaches its highest approximate value. Additionally, a graph is displayed showing the evolution of the best fitness value across generations, highlighting how the algorithm gradually converges toward increasingly better solutions.
