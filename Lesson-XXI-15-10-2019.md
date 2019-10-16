Summary: The lesson started by making a little review of Raids, the we played a game, which was to find differences between two images. Then we started a new topic related to File Systems and all details related to them, which was very interesting because everything was software but related to the hardware, it was a soul and body.


### File Systems

Hardware storage

Time ago disks were seen as lineal sequential 

Just for read and write operations


The operating system provides an abstract representation

Files are **logical units of information** created by processes
 
A disk may contain thousands of them, each one **independent from the other**

Information in files must be persistent (not affected by process creation or termination)

The part of the operating system dealing with files is known as **the file system**

Examples

Ext2, Ext (Linux)

NTFS (Windows)

CDFS (CD Room)

FAT 32 (Windows/OS)

![i_21 4](https://user-images.githubusercontent.com/18080793/66886401-6cbc7880-ef94-11e9-810f-0668e6c1fd41.gif)


**Programmers use an API to interact with the file system**


**Requirements**

Persistence

Speed

Size 

Sharing

Protection

Easy to use

Random Access


![i_21 1](https://user-images.githubusercontent.com/18080793/66886398-6c23e200-ef94-11e9-99d8-3531f4280aaf.gif)


**Disk Permanent Storage**

**Block/Sector**: The smallest writable unit by a disk or FS

**Partition:** Subset of blocks

**Volume:** Name of collection of blocks. Disk or partition

**Superblock:** Where the FS stores its critical information (size, name and others)


**A file is an abstraction mechanism** 

Provides a way to store information on a disk

Shields the user from details of how and where the information is stored and how the disks actually work


 
**There are three common possibilities of reading**

**Byte Sequence Record**

No matter what is inside the file

Unix/Windows uses this approach

Provides maximum flexibility 

These types of files are usually called **plain files**


**Fixed-length Records**

Sequence of fixed-length records each with some internal structure

Read operation returns a complete record and write operation over writes or operates are records

Use in mainframe/midrange operating system


**Tree of Records** 

A file consists of tree of records, not necessarily the same length each containing a key filed 

Tree is sorted

## File Types

**Regular fields:** Contain user information

**Directories:** System of files for maintain the structure of the file system

**Character Special file:** Related to I/O used to model devices as printers and networks


## File Access 

**Sequential Access**

Provide in early operating system

A process could only read all the bytes or records in a file in a node, starting at the beginning 

Used when storage was in a magnetic tape


**Random Access File**

Read bytes or records of a file out of order 

Introduced with the usage of disks 

Essential for many applications, for example databases


## File Metadata 

![i_21 3](https://user-images.githubusercontent.com/18080793/66886400-6cbc7880-ef94-11e9-8369-e925adef91ab.gif)

**Directories** 

Files used to keep track of files

Simplest form of directory system in having files

A hierarchical directory system allowed to have as many directories as we needed grasped in a suitable way 



**File System Implementations**

File systems are stored on disks

Sector 0 of the disk is called **MASTER BOOT RECORD (MBR) and is used to boot the compute**r

At the end of the MBR is the partition table

![i_21 2](https://user-images.githubusercontent.com/18080793/66886399-6cbc7880-ef94-11e9-929c-af182b464933.gif)

**Boot Block:** Small program that leads the operating system in the partition
**Superblock:** Key parameters
**I nodes:** Array of data structures store each metadata


## How to Keep track of which blocks go with which file?

Contiguous allocation: All blocks of a file are physically next one of each other. In these cases, defragmentation is extremely expensive is secondary memory


**Linked-List Allocation:** Keep each file as a linked list of disks blocks. There is not random access.


**I Nodes:** (Index node) Associate each file with a data structure which lists the attributes and disk


1st Pointer

12th to data block

13th indirect block

14th doubly indirect block (128 pointers)

15th triply indirect block


**The main advantage of this scheme is that the i-node need to be in memory only when the corresponding file is opened. Less overhead.** 


![i_21 5](https://user-images.githubusercontent.com/18080793/66886402-6cbc7880-ef94-11e9-8516-d8931e6f32f4.gif)
![i_21 6](https://user-images.githubusercontent.com/18080793/66886405-6d550f00-ef94-11e9-948b-173115ea28ed.gif)
![i_21 7](https://user-images.githubusercontent.com/18080793/66886406-6d550f00-ef94-11e9-9b75-ec6c0b1334cd.gif)
![i_21 8](https://user-images.githubusercontent.com/18080793/66886407-6deda580-ef94-11e9-87a3-4d9091eff5e9.gif)


