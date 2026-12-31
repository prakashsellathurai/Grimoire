## Tradeoffs

>There are no solutions; there are only trade-> offs. […] But you try to get the best trade-off you can get, and that’s all you can hope for. - Thomas Sowell,

An application is data intensive if data management is one of the primary challenges in developing the application. while in compute intensive systems the challenge is to parallelize a very large computation.

## Primer
Standard building blocks 
- Store data so that an application finds it later (databases)
- remember the result of an expensive operations to speed up reads (cache)
- Allow users to search data by keywprd(search indexes)
- Handle events and data changes as soon as they occur(Stream processing)
- periodically cruch a large amount of accumulated data (batch processing)


A commercial transaction that took place is stored in a database hence the term transaction. any sort of basic CRUD acces pattern takes place in operational systems, An operational system typically looks up record by point query along with CRUD these access pattern is called Online Transation Processing (OLTP). while BI word analytical query involves scans over larges number of records and aggregate stats these types of access pattern in called Onlie Analytical Processing (OLAP). 

Data Warehousing is the separate database where analytics is ran since each product data is spread across multiple operational systems and schema may not be good for OLAP systems in addition with expensive query that may affect OLTP. Data Warehous receives continuous stream of updates via ETL Extract transform and load or ELT (where load and transform step is swapped). The Data lake is centralized repository holds  a copy of data obtained via ETL process . diffrence from datawarehouse is simply datalake is the collection of database records, encoded in avro or parquet, it may also contain images, videos and embeddings etc.

As a general rule high level abstractions tend to oriented towards particular use case if your needs are met use high level abstraction if none exists built it yourself

