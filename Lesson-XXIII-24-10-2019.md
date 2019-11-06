Summary: This lesson took 1 hour, due to the professor had a personal emergency. Last lesson the class was divided in three groups in order to present a different compression algorithm, in my group the LZW Algorithm was assigned. Besides explain the algorithm and how it works, we must to organized an activity to review different concepts explained before, we diced to make a letter soup. 

## LZ77

LZ77 also known as the spine of the modern compression algorithms 

**How it works?**

****Anticipation Buffer:** Distance form the beginning to the star of the repetitive sequence**

**Search Buffer:** The element to search and compare

The first value points to the one which I return, the second one it the ones to be copied and the third one is the one to place.

**In other to read more about this algorithm the following sites can help you:**

https://www.ecured.cu/Lz77

https://www.youtube.com/watch?v=l7xeA6py9zM


## LZ78

The most used compression algorithm 

The string is split in little pieces in order that one piece is the same to the last one before

Is the same plus one symbol

**In other to read more about this algorithm the following sites can help you: **

http://webdiis.unizar.es/~elvira/LZ.pdf

https://www.youtube.com/watch?v=2PZz-8O3L6A

## LZW 

- Lossless compression algorithm developed by Terry Welch in 1984 as an improved version of the LZ78 algorithm

- The key is to breed on the fly, and automatically in a single pass

a dictionary of strings that are within the text to be compressed

- This allows the file to be rendered when it is compressed
of this dictionary

- Each individual character of the text to be encoded is assigned an equivalence
from 0-255 with this the input table is formed

- This allows you to represent each element in a simpler way

- On the fly he identifies repeated sequences in the data
and add them to the code table

- Finally, the recodification of obtain taking each code of the file and
translating it from the compressed file with respect to the table

- It came to be used moderately, but in all its breadth in the compress program

- It was widely used since it became part of the GIF graphic format in 1987

- It became the first widely used general purpose data compression method.

- In long texts, compress approximately half of the original size.

### IN ORDER TO EXPLAIN IN A BETTER WAY THIS ALGORTIHM I MADE THE FOLLOWING VIDEO (IS IN SPANISH)
https://www.youtube.com/watch?v=gptJ6p59W-U
