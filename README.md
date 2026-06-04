# Introduction
The point of this project was to revisit some fundamentals. I compared a closed-form solution to a gradient descent optimiser for linear regression. I used the [California Housing dataset](https://scikit-learn.org/stable/datasets/real_world.html#california-housing-dataset), extending the original dataset with 25,000 random features. My mathematical notes are [here](./linear_regression.pdf). 

# Findings 
1. Gradient descent needs roughly 500-1000 epochs to get similar results as the closed-from solution. For example, the validation loss for the closed-form solution is 0.25. For gradient descent with 100, 250, and 500 epochs, the losses are 1.11, 0.43, and 0.32 respectively. 

2. On a 2023 MacBook Pro, the closed-form solution takes 3 minutes with 20,000 features and 7 minutes with 25,000 features. Gradient descent needs roughly a minute or two to get similar losses.

![Fig 1 Time closed-form](./img/time_closed_form.png)

3. The memory consumption of the close-form solution grows disproportionately. For example, a back-of-the-envelope calculation using tracemalloc shows that going from 15,000 to 25,000 features almost triples memory requirements from roughly 3 to 9 gigabytes. Gradient descent uses less than a gigabyte, irrespective of the number of tested features.

![Fig 2 Memory closed-form](./img/memory_closed_form.png)
