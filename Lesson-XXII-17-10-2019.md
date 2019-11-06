Summary: The lesson started with an introduction to compress algorithms giving by the professor, he explained the two types of them, and their requirements, he gave curious examples of the too. Then when we finished the Huffman algorithm, he assigns us to solve an algorithm by a giving sentence, that exercise must be checked with the tutor in order to check if it was solved in the correct way. The class was divided in three groups, each of them will present a different Compress 
Algorithm in the next lesson.

### Compression Algorithms 


In simply words is a reduction of bits


**Lossy Compression:**  Part of the information is lost

**Lossless Compression:** 	Identify and eliminate static and redundancy, no information is lost


The process of reducing the size of data file is referred as data compression


It is useful because reduce resource usage, such as data storage, space or transmission capacity.


Examples


## Lossy Compression

Part of the original message is lost

This means the original sequence cannot be regenerated from the compressed sequence

Uses inexact approximating to represent the content 

Well-design lossy compression technology often reduces file sizes considerately before degradation is noticed by the end user

Most commonly used to compress multimedia data (audio, video, images) specially in applications such as streaming media


## Lossless compression 

Allows the original data to be perfectly reconstructed from the compression data


**Huffman code (David Huffman)**


Most prevalently used of compression algorithms

Assigns binary codes to the shortest as possible to the symbols that occur most frequently in the data

Symbols infrequently   


To those files to compress, make a statistic (count the most repeating bytes) 

Arrange in order in a list 


1-	If the list contains just one element the algorithm finish

2-	The two smallest are select with the lowest change to appear

3-	The junction (F) is product for the first two elements

4-	F is added to the linked list

