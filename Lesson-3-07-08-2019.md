Summary: The professor started the class by calling one student, at the same time this one called another one, the pourpuse was to explained what we studied in the last two lessons. On the second lesson our professor told us to investigate about STACK and HEAP, he called again two classmates in order to explain the concepts. The rest of the lesson was a deep explanation about HEAP and STACK their advantages and disavantages, when to use them, their importance and way to use them too. 

![i_3 1](https://user-images.githubusercontent.com/18080793/62671615-d7c64f00-b954-11e9-83df-5fe4ab34f71b.gif)

A program in execution is named “process”, has a well known structured for its memory 
Each program has its own space on memory

***three process with the same code can be executed breaking the relation between one process to start/continue another one

--------if the stack and heap sections collide the program will crash 



![i_3 2](https://user-images.githubusercontent.com/18080793/62671723-355a9b80-b955-11e9-9d39-4fd91744a28c.gif)

**STACK**
Section of memory layout. Behaves an LIFO (last in. first out) just like any given stack

Composed of a set stack frames each frame is so FUNCTION CALL

When a FUNCTION IS CALLED, a new stack frame is inserted in the stack

When a FUNCTION RETURNS, a stack frame gets removed


******in a void method **there´s an implicit return**

STACK FRAM contains at least the following return call

**1-**	Storage space for all automatic variables for the new called function

**2-**	Line number of the calling function

**3-**	Arguments or parameters of the called function


**STACK**

Is your friend, it manages the memory for you, it´s transparent to the programmer

When a stack frame is popped from the stack all the storage is automatic freed

There is a well-known limit on variable size

Variable scoping can help you understand how the stack works 



![i_3 4](https://user-images.githubusercontent.com/18080793/62671790-6935c100-b955-11e9-96c5-b73d23cafaf7.gif)


**HEAP**

It is not managed automatically; you must be careful when dealing with it

The programmer has to interact directly with the heap

**1-**	Allocate memory
**2-**	Deallocate/ free memory
**3-**	Resize memory

**HOW DOES A PROGRAM TALKIS WITH THE HEAP?**

The programming language provides an API for this 

**C++**

ASSIGNED **malloc / calloc**

Relocate **realloc**

Realized free

Caveat ---- warning
 

Memory leak the space of memory I forget to free


One case can be if there´s not enough space to locate a variable, for example a list or an array, but it needs an "x nummer" og memory cells, the problem is those spaces are separate so the program fragments the memory in order to relocate everything to five the need space 

** **
**WHEN TO USE THE HEAP**

Need to allocate large block of memory (large array or data structure)

Need to keep the variable a long time

Need to create a structure that grows dynamically 




**WHEN TO USE THE STACK**

Only small variables of well-known types

Known the variables will not grow dynamically

Need persist variable only in the scope that they are being used


![i_3 5](https://user-images.githubusercontent.com/18080793/62671793-6b981b00-b955-11e9-9756-a47fab5f1e18.gif)


**Pointer**

MOST powerful features of C, but one of the most feared 

Can manipulate memory

A pointer works different It does not store the value directly, it just points to it

A pointer stores a reference to another value. It stores the memory address of a value in memory

A pointer in C is a special type

When a pointer is declared, memory is allocated for it


**How much memory?**

Because a pointer stores a memory location is an integer 

How many bytes does a pointer need?

Any pointer takes the same amount of space of an integer but the amount depends of the programming language




![memory 3](https://user-images.githubusercontent.com/18080793/63387920-eef93980-c363-11e9-9ff5-b745b9b1a2a8.gif)


**1. Text Segment:**  Is one of the sections of a program in an object file or in memory, which contains executable instructions. As a memory region, a text segment may be placed below the heap or stack in order to prevent heaps and stack overflows from overwriting it.


**2. Initialized Data Segment:**  Contains the global variables and static variables that are initialized by the programmer. Note that, data segment is not read-only, since the values of the variables can be altered at run time.


**3. Unintialized Data Segment:** Often called the “bss” segment, named after an ancient assembler operator that stood for “block started by symbol.” Data in this segment is initialized by the kernel to arithmetic 0 before the program starts executing. 

For instance a variable declared static int i; would be contained in the BSS segment.

For instance a global variable declared int j; would be contained in the BSS segment.

**4. Stack:** The stack area contains the program stack, a LIFO structure, typically located in the higher parts of memory. 

**5. Heap:**   Heap is the segment where dynamic memory allocation usually takes place.






