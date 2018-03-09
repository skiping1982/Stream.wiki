# **Welcome to the Streaming wiki!**
## [I]Data set
in terms of here topic, we discuss Unbounded and bounded. 
Unbounded: Infinite, generated continuously 
Bounded: Finite, unchanged datasets
one notice here, in real world example, many considered "batch" or "bounded" data are actually unbounded. this is true whether the data is stored in sequential storage or log-system-like. 
e.g. unbounded data set
* End user interaction with mobile
* sensors measurements
* Financial 
* log 
## [Q] batch vs Stream (Execution models) 
what's Streaming, that is actually the first one we have to understand, given the background of most guys working on data processing system, the data we are dealing with becomes more frequent from time dimension, huge from load dimension, un-structured from data perspective, the program we made for dealing with anticipated data load with known format. it's nature you have your own definition of streaming, however one good article is helpful to have every one share the same stance and go to know more on streaming processing. [the world beyond batch](https://www.oreilly.com/ideas/the-world-beyond-batch-streaming-101) 
there, stream is mentioned as "**a type of data processing engine that is designed with infinite data sets in mind. Nothing more**." that indicates, we are talking more on data processing engine rather than data itself. 

* stream is about processing engine, unbounded data is about data itself. 

* unbounded data processing is not equal to streaming, as batch data can also be used to deal with that 

* Low-latency, approximate, and/or speculative result, streaming can also be designed to balance correctness, and batch system can also used to(if that's designed to be able to deal with low-latency data) have low-latency. 

it appears to be that in a time there is architect that maintaining 2 pipes for so called online and offline, that somehow emphasize difference of batch and streaming processing, however the target of our system should be well-designed enough and in that sense, i seconds the notion "streaming should be super-set of batch" that we use that streaming processing system to deal with data. 
but how to do that, as we have to support low-latency and correctness(instead of approximate or speculative result)

## [Q]Event time & Processing time
in an ideal world, those 2 can be equal to each other. however most of the time, we found ourselves like skew, that's latency we talk about and that's the requirements we have in terms of real time kind processing. 
basically Event time is when thing happens and Processing time is when that thing had been identified by your engine. 
e.g. in Flink, the event time is depicted as https://ci.apache.org/projects/flink/flink-docs-release-1.3/dev/event_time.html

## Streaming Mode
so here to make it straight, the engine we are talking about is to have a system, dealing with unbounded data set and having low latency, meanwhile also care about correctness. 
that depends on the nature of data set and also the way we build our execution engine upon it. 
e.g 
* time-agnostic event, we simply can treat those as sum of bound data, e.g. filter out user separate data. 
* approximate result, like Top-N access etc. you don't actually need specific attention to time domain(at least the source data) 
* processing time base, that's the easy one to have with window but that may cause wrong out put in case of delayed source data, that's why what we really need, most of time is following one
* event time base, there could be fixed window or session, however to cope with the data(nature), we should consider things like buffering to handle late coming data and also how to figure out data completeness. 

also if we take the primitive goal of steaming processing, which are low latency to process unbounded data and correctness. we now look in to some approach like window and trigger in terms of data processing algorithm. 
introduction in streaming 101 and Flink as well to have a solid understanding of Fixed Window/Heuristic window https://www.oreilly.com/ideas/the-world-beyond-batch-streaming-101
in Flink it's called tumbling window and sliding window. 
https://ci.apache.org/projects/flink/flink-docs-release-1.3/dev/windows.html
Point is you should have logic to transform unlimited data to relatively practical data from processing perspective. (however to consider the major difference of Batch and Stream, you should have other means like trigger or watermarks to make the processing engine as a whole is well designed for unbounded data processing. 




# Backup 
## Factors
here we are about to talk potential problems with windowing, state, and out-of-order data. 
### Windowing
it's pretty straightforward that we consider unbounded data set actually as sum of bounded data set, but that may introduce great delay given the nature of distributed computing what if the data source due network, what if data processing after data collection which may introduce totally wrong temporal output. 
Session: 
### State in scope of Stream processing 
as we decided previously. there is actually much similarity of batch system we are used to and stream processing we are discussion, while in terms of business logic, i mean the thing you are dealing with. take the example of one system of data collection, you may still need convert, join, pass, this is also to on line AD online recommendation system. point is the business of your batch or streaming processing system are kind of same and that in terms of some processing pattern is also same. the difference we discussed above are valid and that's from other angle. 
Take one post [Why local state matters in stream processing](https://www.oreilly.com/ideas/why-local-state-is-a-fundamental-primitive-in-stream-processing) 
### out-of-order data 

# Reference 
* Tyler Akidau, The world beyond batch: Streaming 101 https://www.oreilly.com/ideas/the-world-beyond-batch-streaming-101
* Typler Akidau, The world beyond batch: Streaming 102 https://www.oreilly.com/ideas/the-world-beyond-batch-streaming-102
* Jay Kreps, Why local state is a fundamental primitive in stream processing https://www.oreilly.com/ideas/why-local-state-is-a-fundamental-primitive-in-stream-processing