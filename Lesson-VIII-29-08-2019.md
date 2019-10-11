Summary: The lesson started as always do, the professor called one student in front of the class and he told us what we studied in the last class. The we finished all about hash and how to deal with collisions on them. The focus of the class was to study pathfinding and all its types and their characteristic we end the class by making our own pathfinding we calculate the H and G to get the F of the Heuristic. 


**PATHFINDING** 

Finds the shortest route between two points

Used to solve mazes 

It´s bases on Dijkstra algorithm 

We can abstract its functionally by saying is an algorithm 

Explore their adjacent nodes and selecting the closet 

Usually implemented as an algorithm running on a matrix



**Simplest Form**

There are not obstacles just compare X and Y axis to got to the target

**Random bouncing** 

Simplest form with obstacles

Shouldn´t be used 

Has a dumb behavior

Goes to the target directly


**Object tracing** 

If you follow the wall on your left or right, you’ll find de solution
 
If you meet with an obstacle you surround it 


**Breath-First Search**

Base graph 

Calculates all the spaces and moves one by one

Inefficient

Diagonal moves vs Horizontal moves  

Assumes the same distance no matter the direction, horizontal, vertical or diagonal 


**Distance First Search** 

The different in every direction is different 


**Distance First Search** 

The different in every direction is different 

Better Heuristic Pathfinding 

Based on the shortest path to the target 

The algorithm will make better decision, will process cells, take less time to perform the calculation and you will get a much smarter route

This algorithm maybe does not find the optimal way



### ## ## ### **A***

![i_8 2](https://user-images.githubusercontent.com/18080793/63993024-e0b9c480-caab-11e9-905b-3c7286ddb157.gif)
Precise 

One of the most commonly used in games programming

It’s extremely configurable to the particular type of game and map

Add the initial point to an open list, it will be store as a father

Check the adjacent cells to the initial point, the add them to the open list while the initial point pass to the close list and this action will be repeat until reach the target

A formula to get the path to the target 

![i_8 1](https://user-images.githubusercontent.com/18080793/63993021-def00100-caab-11e9-900d-b36b242402cb.gif)

**A* has to assign a cost to the movements horizontal, vertical and diagonal **

We have to choose the cell with lowest F score

**How to calculate H?**



G value **10 to horizontal and vertical movements** and **14 to diagonal movements**

      **Euclidian Distance**

dx = targetx – currentx

dy = targety - currenty 

**h = sqrt((dx*dx) + (dy-dy))**


      **Manhattan Distance**

dx = abs (targetx – currenty)

dy = abs (targety – currenty)

**h = dx + dy** 


![i_8 3](https://user-images.githubusercontent.com/18080793/63993026-e2838800-caab-11e9-88b4-eff9ac845a3c.gif)
