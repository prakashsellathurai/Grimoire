## Tradeoffs

>There are no solutions; there are only trade-> offs. […] But you try to get the best trade-off you can get, and that’s all you can hope for. - Thomas Sowell,

An application is data intensive if data management is one of the primary challenges in developing the application. while in compute intensive systems the challenge is to parallelize a very large computation.

Standard building blocks 
- Store data so that an application finds it later (databases)
- remember the result of an expensive operations to speed up reads (cache)
- Allow users to search data by keywprd(search indexes)
- Handle events and data changes as soon as they occur(Stream processing)
- periodically cruch a large amount of accumulated data (batch processing)

