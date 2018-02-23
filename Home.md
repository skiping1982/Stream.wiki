# **Welcome to the Stream wiki!**
## [Q] batch vs Stream
what's Streaming, that is actually the first one we have to understand, given the background of most guys working on data processing system, the data we are dealing with becomes more frequent from time dimension, huge from load dimension, un-structured from data perspective, the program we made for dealing with anticipated data load with known format. it's nature you have your own definition of streaming, however one good article is helpful to have every one share the same stance and go to know more on streaming processing. [the world beyond batch](https://www.oreilly.com/ideas/the-world-beyond-batch-streaming-101) 
there, stream is mentioned as "**a type of data processing engine that is designed with infinite data sets in mind. Nothing more**." that indicates, we are talking more on data processing engine rather than data itself. 

* stream is about processing engine, unbounded data is about data itself. 

* unbounded data processing is not equal to streaming, as batch data can also be used to deal with that 

* Low-latency, approximate, and/or speculative result, streaming can also be designed to balance correctness, and batch system can also used to(if that's designed to be able to deal with low-latency data) have low-latency. 


***
## Reference 
* Tyler Akidau, The world beyond batch: Streaming 101 https://www.oreilly.com/ideas/the-world-beyond-batch-streaming-101
* Typler Akidau, The world beyond batch: Streaming 102 https://www.oreilly.com/ideas/the-world-beyond-batch-streaming-102