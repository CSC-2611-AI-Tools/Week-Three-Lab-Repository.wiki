
# Requirements
You should create a Jupyter Notebook that includes BOTH code and descriptions outlining your solution to this problem. Your solution must include:
- [x] A title cell with a high-level description of the problem your notebook is presenting
- [x] At least three functions
- [x] At least one function must include a “docstring” and you should demonstrate its usage (help()) by including a cell that uses the docstring.
- [x] At least one of your functions should include a default argument
- [x] A clear markdown description before every cell
- [x] Relatively short (less than 30 lines) code cells
- [x] A clearly indicated calculation cell that allows a user to change a group size variable (G) and a number of simulations variable (N) 
and prints the answer to the question: “The probability of a group of size G having a common birthday is ____%”
- [x] A function that calculates the group size that is the smallest group size to have a probability of greater than 50% that two people share 
the same birthday.
- [x] Benchmarking of the performance (timing it takes to run) the longest-running cell including an explanation of the difference in 
performance between running on your laptop and the cluster.
- [x] You can use magic commands such as %%time at the top of the cell to accomplish this. 

## Note
To make the Monte Carlo simulations work, you will need to create uniformly-distributed random numbers.  To do this in python, you can use 
the “random” library by adding the following command at the top of your notebook: "import random"  Then you can generate an example random 
birthday with this command: "random.randint(1,365)"