Summary: The professor started the lesson explaining the project 1 and all its characteristics, the he gave us back the quiz 2 and we checked it. Then he called one student in front of the class, in order to explain what we studied in the last lesson, all about Algorithms and it analyzes, he continued explaining other details about them, he focused on the time and we realized in how the time works in an algorithm execution and how to calculate it. The second part, was an introduction to search algorithms, we studied some of them.

**What is time?**

CPU time, is the amount of cycles, in order words the number of instructions in a time interval.


![i_7 1](https://user-images.githubusercontent.com/18080793/63907698-ada70080-c9d9-11e9-9845-76c0cfa49fda.gif)


**Clock speed**

Frequency at which the CPU is running

Measured in hertz or gigahertz

Higher frequency is higher clock rate (IPC)

Cycles per instruction (clock cycles or just clock)

Instructions per second


**ELEMENTARY INSTRUCTIONS (constant time) vs COMPOSED INSTRUCTIONS**

That always takes the same time and this time is independent of the input size

We do not care about how many cycles the instructions need

T is a variable depends of hardware and software

T is the time require to execute the instructions

![i_7 3](https://user-images.githubusercontent.com/18080793/63907708-b26bb480-c9d9-11e9-983a-6a546fe41993.gif)

![i_7 2](https://user-images.githubusercontent.com/18080793/63907701-b0a1f100-c9d9-11e9-89e5-6d7fe7a9e3be.gif)

**EXAMPLES:**

int a = 2;   **2T**

int b = a + 2;  **3T**

arr[a] = 2;   **2T**

![i_7 4](https://user-images.githubusercontent.com/18080793/63907713-b566a500-c9d9-11e9-94a9-d445bdfaedca.jpg)



![i_7 5](https://user-images.githubusercontent.com/18080793/63909682-d5e62d80-c9e0-11e9-8948-129841f5078c.gif)

**The "n" in the expression define the grow of the algorithm**


Find a mathematical expression that represent the code

We must to focus in the part who grow 


![i_7 6](https://user-images.githubusercontent.com/18080793/63910449-f4015d00-c9e3-11e9-8092-0c0ac2006a79.gif)


**Asymptotic Notion**

How execution time grows, input size grows

Captures the behavior of the algorithm with the big inputs 

Analyze the function in the limit

![i_7 8](https://user-images.githubusercontent.com/18080793/63910442-ecda4f00-c9e3-11e9-86f8-2e855533c124.gif)

**BIG O**

![i_7 9](https://user-images.githubusercontent.com/18080793/63910448-f1066c80-c9e3-11e9-955b-ad1f7c9a7da9.gif)

**Example**

2N^3 +2N^2 +log10(N) + 333

**BIG O (2N^3**)  IS THE WORST SCENARIO 

Sometimes in order to make an algorithm more efficient we must no focus in the big O (worst scenario), maybe by solving the Big O with a lower level we can fix it, and finally if we can, reducing the higher Big O can be a good solution as well.

![i_7 10](https://user-images.githubusercontent.com/18080793/63990928-0abab900-caa3-11e9-8340-fce462869226.gif)

**Search Algorithms** 


**Sequential Search**

Simplest 

Has an O(n) complexity, for it has to pass trough all elements in a list or array

Search in a vector, array or list

Worst Case (element not fond) 

![i_7 11](https://user-images.githubusercontent.com/18080793/63990932-0d1d1300-caa3-11e9-9078-db53cb5ebe11.jpg)

**Binary Search**

It only works in a sorted array

Compares the input element with the middle of the array

If the input element matches return the index to that element 

**REMEMBER**

If the element is lower than the one in the middle search in the left side

If the element is higher than the one in the middle search in the right side

**O (log (N)) complexity**

![i_7 12](https://user-images.githubusercontent.com/18080793/63990936-0ee6d680-caa3-11e9-8010-867051006e38.gif)


**Interpolation Search** 

A modification of BS

Calculate a better middle number

Based on the idea of looking a person in a phonebook

**O(n) complexity**

**Formula:**
**Middle = low + ((number – array[low]) – (high – low)) / array[high] * array[low]**


**Hashing** 

Key – slot

Maps large sets of data in small sets

Transform key into indexes

Fast search method

Can map several keys to the same index 

Slot in the hash table has assigned a set of data 

Each slot is called bucket


![i_7 13](https://user-images.githubusercontent.com/18080793/63990938-11493080-caa3-11e9-9cde-14a286a7a627.gif)

**Methods**

**Mid-Square** 

Squares the key value

Takes the middle r digits result

It gives a value between 0 and (2^r – 1)

Truncation method

Ignore part of the key and use the rest as the array index

Don’t need to get successive numbers


**Folding method**

Divide the key inputs

Combine these parts

For example, divide a number of 8 digits in groups of 3 digits and sum this groups 


**Hash maps problems** 

**(When 2 keys have the same index)**

Collisions are practically unavoidable

Two or more keys with the same index 

Wrong choice of hash function


**HOW TO DEAL WITH COLLISIONS?**
The following article has a deep explanation in how to deal with collisions 

**https://runestone.academy/runestone/books/published/pythonds/SortSearch/Hashing.html** 


