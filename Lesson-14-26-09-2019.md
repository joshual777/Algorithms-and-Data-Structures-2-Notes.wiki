Summary: On this lesson we started the topic about Algorithms Design techniques, and we started with Genetic Algorithms which was one of the best topics, this lesson we focus on study them deeply. 

### GENETIC ALGORITHMS

Genetic Systems are being study to optimized engineering problems 

Invented by Henry Holland

Inspired on biological process

The implement 

Natural Selection

Genetic Inheritance 

Mutation

Those concepts come from Charles Darwing

**They are search algorithms, adaptative and heuristic**

Represent an intelligent explanation of a random search use to solve optimization problems 

Is no random at all

They are mixed between a random factor and historic information analysis


**What have to be defined?**

Find a genetic representation to the solution domain

Pick and elaborate a fitness function to evaluate the solution domain

![i_14 1](https://user-images.githubusercontent.com/18080793/65824948-162e0b00-e22e-11e9-9ee4-d049475d4fc8.gif)

**How it works?**

Start with a random population, this is called **FIRST **
**GENERATION**

In each generation, fitness of every individual is calculated
 
Several individuals are selected from the current population based on their fitness

The individuals are combined to obtain new ones

Some of them are eliminated from the new population

Once a new generation is created, the next generation is used in the next iteration of the algorithm


**WHEN TO STOP?**

1-	Reach a maximum number of generations

2-	There is no change in the genetic material

3-	A suitable solution may or may not have reach

4-	How many generations have passed to reach a specific 
individual?

 **FITNESS FUNCTION**

Define over the genetic representation

Measures the quality of a given solution

Defines which solutions have much more probabilities of survive and reproduce

![i_14 2](https://user-images.githubusercontent.com/18080793/65824952-1af2bf00-e22e-11e9-8d16-bbdb7cd5b52e.jpg)


**INITIAL POPULATION**

Random

Population size depends on the problem (Usually has several hundreds or thousands) 

Solution may be seed in areas where optimal solutions can be found

A small population can give you a local maximum 

A huge population requires to much computational resources (solution may never find)


**More**

Individual any possible solution

Population group of all the individuals 

Search space: All the possible solutions for a problem

Chromosome: Scheme/blueprint for an individual

Trait Aspect of an individual 

Genome collection of chromosomes for an individual 


**REPRESENTATION OF THE SOLUTION**

Typical representation of the solution is an array of bits

Try to use a fixed length representation, this will easy to the crossover

For example, in a problem, it can be a representation of our problem


**BIT VECTORS**

Specialized type of work with a bit array (Boolean value)

No waste spaces 

This is not a type “bit” in the programming languages, we work with bigger types to represent a bit array

Save space when are going to transfer data over

Efficient use of resources

Used to compress data and encryption algorithms 

Int bit_vector = 0


**Solution**
During each generation you select a part of the population 
Selected individuals can improve the fitness 


**First generation**

![i_14 3](https://user-images.githubusercontent.com/18080793/65824954-1dedaf80-e22e-11e9-8d79-fd769e1408e2.gif)

![i_14 4](https://user-images.githubusercontent.com/18080793/65824955-20500980-e22e-11e9-8f76-7087b0b32aa1.gif)

![i_14 5](https://user-images.githubusercontent.com/18080793/65824959-234afa00-e22e-11e9-920b-fa3e7adeed52.gif)

**Mutation** 

Low probability 

Select a random bit

And 1 discord overflow


**Inversion**

Very low probability 

Select a random chain of bit and apply complement to this chain



![100-x-men-feat](https://user-images.githubusercontent.com/18080793/65825167-fc41f780-e230-11e9-813b-c59816671775.gif)
