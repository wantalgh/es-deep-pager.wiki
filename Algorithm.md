Fast deep paging queries on distributed databases  
***

# Problem  
Performing paging queries in the database requires skipping some data and then obtaining some data, Corresponds to the from and size parameters of elasticsearch query, When paging, at least from+size data need to be traversed and processed. When the paging is too deep, the amount of data that needs to be traversed is very large, consuming a lot of system resources.  
Distributed processing is a common way to accelerate operations. However, in deep paging scenarios, directly performing deep paging queries will consume system resources and query time several times. Distributed databases usually set up multiple data nodes and then use the MapReduce algorithm to filter and aggregate data. When performing paging queries, each node needs to process and pass from+size data. The more data nodes there are, the more the system query burden increases.  

# Solution  
To reduce the paging query burden of distributed databases, it is necessary to reduce the values ​​of the from and size parameters that the distributed database needs to process while ensuring that the page data range query is correct.  

## Lower the from param
The from parameter indicates how many records to skip when querying.  
When the data is a well-ordered set, after determining the sorting order, if the data range to be queried is close to the end of all eligible data, then traversing and reading the data from the back to the front can reduce the from value that needs to be processed. For example, if there are 10,000 records in total, and the query requires skipping 9,000 records from the beginning and then taking 100 records, if the data is read in reverse order, skipping 900 records from the end of the data set and then taking 100 records is the data range that the original query wants to read. After reading, reverse the inverse order of the data.
```
(total: 10000, sort: asc, from: 9000, size: 100) = (total: 10000, sort: desc, from: 900, take: 100)
```
  
If the data has a unique number, when using these numbers for sorting queries, you can specify a suitable number. As long as you exclude the data before this number and then get the data after this number, you can greatly reduce the from parameter of the query. For example, for a data set s and a unique number column id, query data in ascending order of id according to condition c, and skip the first f items in the query result, that is:  
```
POST s/_search
{
    "query": c,
    "sort": { "id": "asc" },
    "from": f
}
```

If there are n records with id less than or equal to i among the qualified data, then you only need to change the query condition to "c and id > i", then the from value can be reduced to f-n, and the query result is consistent with the original query. That is:  
```
POST s/_search
{
    "query": c and id > i,
    "sort":  { "id": "asc" },
    "from": f - count(c and id <= i)
}
```

Finding the right i value is the key to success. To determine whether the specified i is appropriate, we need to count the amount of data before i, this is, count query. Count query can be accelerated by MapReduce algorithm, which is an operation that distributed databases are very good at. With the binary search algorithm, it can quickly find the right i value with only a small consumption of system resources.  

## Lower the size param
As long as the data has a unique number and is queried in order of this number, when the size value is too large, the data that meets the query conditions can be read in batches. For example, you can first read a small batch of data, and then scroll to read the next small batch of data after the sequence number of the last record of the read data until all the data that meets the conditions is read. In this way, each batch of data reading operation executed by the database has a smaller size parameter.  

