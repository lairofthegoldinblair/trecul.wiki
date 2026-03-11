
## Trecul Query Language 
The Trecul Query Language is the the
record manipulation language used for handling data within the Trecul
library.  TQL has embedded primitive types (e.g. integers, decimals,
strings) as well as simple type system that allows for the definition
of records/structs out of those types.  Currently, there are no
facilities for defining arrays or nested records (hence no support for
nested collections).  TQL uses a syntax that is borrowed from SQL
hence should be relatively easy to learn.

### Builtin Data Types 

Builtin primitive data types  are as follows:

| Name | Description|
| ------------- | ------------- |
|BIGINT|Signed 64-bit integer|
|CHAR(N)|A fixed length array of single byte characters|
|CIDRV4|IPv4 Internet Address Block|
|CIDRV6|IPv6 Internet Address Block|
|DATE|A date in the Gregorian calendar|
|DATETIME|A date in the Gregorian calendar with a time in second granularity (there may in fact be reliable millisecond granularity but I don't test for that).|
|DECIMAL|A fixed length decimal with 34 digits of precision for fixed point arithmetic|
|DOUBLE PRECISION|IEEE double precision floating point value|
|INTEGER|Signed 32-bit integer|
|INTERVAL|Represent time duration measured in certain time granularities.  Currently INTERVAL types may be created by TQL expressions but it is not possible to define external data with INTERVAL types.|
|IPV4|IPv4 Internet Address|
|IPV6|IPv6 Internet Address|
|REAL|IEEE single precision floating point value|
|SMALLINT|Signed 16-bit integer|
|TINYINT|Signed 8-bit integer|
|VARCHAR|Variable length single byte strings|

Note that TQL currently does not support either Unicode or collation sequence on CHAR/VARCHAR types.  Behavior of single byte strings is controlled by the underlying locale of the operating system.

### Builtin Operators 

| Name | Description|
| ------------- | ------------- |
|AND|Logical AND|
|CASE|CASE expression|
|CAST|CAST an expression to a different datatype|
| &|Bitwise and operator|
| ~~|Bitwise not operator|
| ~| |Bitwise or operator|
| ^|Bitwise xor operator|
| /|Division operator|
| =|Equality operator|
| >|Greater than operator|
| >=|Greater than or equals operator|
| <|Less than operator|
| <=|Less than or equals operator|
| -|Binary subtraction or unary negation|
| %|Integer modulus|
|NOT|Logical NOT|
| <>|Not equals operator|
|OR|Logical OR|
| +|Binary addition|
| *|Binary multiplication|
|>>|Subnet contains operator|
|>>=|Subnet contains or equals operator|
|<<|Subnet contained by operator|
|<<=|Subnet contained by or equals operaor|
|&&|Symmetric subnet contains or equals operator|

### Builtin Functions 

TQL expressions can use the following functions.

| Name | Description|
| ------------- | ------------- |
|date|Extracts the date from a datetime|
|datediff|Returns the number of days between two DATE values|
|dayofmonth|Returns the day of the month (1-31)|
|dayofweek|Returns the day of the week (1-7 with Sunday being 1)|
|dayofyear|Returns the day of the year (1-366)|
|exp|Calculates the exponential base e.|
|family|Returns IP family (4 or 6) of IP or CIDR datatype|
|from_unixtime|Converts from number of seconds since 1970-01-01 UTC to a DATETIME |
|greatest|Calculates the largest value among its arguments|
|julian_day|Returns the Julian Day of a DATE |
|last_day|Returns the last date of the month containing the date argument|
|least|Calculates the smallest value among its arguments|
|length|Returns the length of a string|
|lower|Converts a string to lower case|
|ltrim|Strips whitespace from the beginning of a string|
|masklen|Returns prefix length of IP or CIDR datatype (IPV4 values have masklen 32 and IPV6 values masklen 128)|
|md5|Calculates the MD5 checksum of its argument|
|month|Returns the month of a date (1-12)|
|rtrim|Strips whitespace from the end of a string|
|sqrt|Calculates the square root of a DOUBLE PRECISION number|
|substr|Extracts a subtring from a string|
|trim|Strips whitespace from the beginning and end of a string|
|upper|Converts a string to upper case|
|unix_timestamp|Converts a DATETIME to the number of seconds since 1970-01-01 UTC|
|utc_timestamp|Returns current date and time in UTC|
|year|Returns the year of a date (1-12)|

TQL also support the following aggregate functions that may be used in group by and calculations.

| Name | Description|
| ------------- | ------------- |
|MAX|Compute the maximum of values in a group|
|MIN|Compute the minimum of values in a group|
|SUM|Compute the sum of values in a group}

#### greatest(value1, value2, ...) 

#### least(value1, value2, ...) 


## Graph Language
Dataflow graphs are similar to Unix pipelines and are built using a simple scripting language that is modeled on the Graphviz DOT format.  The pseudo-BNF is TODO.  
There are 2 kinds of statements that one uses when building graphs.  The first type of statement creates a node in the graph called an operator (analogous to a Unix command in a pipeline).  Operator creation identifies the type of operator created, provides arguments to that operator and optionally gives a name to the operator.

Example 1) Create a operator of type ```filter``` with name ```f``` and provide it the argument ```where``` with value ```t1w4 > 1 AND t3w4 > 0```.

```
f = filter[where="t1w4 > 1 AND t3w4 > 0"];
```

Operators in a dataflow graph have inputs and outputs that are called ports.  Ports between operators in a dataflow graph are connected by ```arrows```.

```
f = filter[where="t1w4 > 1 AND t3w4 > 0"];
d = devNull[];
f -> d;
```

Dataflow graphs maybe run on a desktop independently of Hadoop but may also be run in our Hadoop cluster as map reduce jobs.

## Dataflow Operator Reference
The following is the list of operators that are available in Trecul.

| Name | Description|
| ------------- | ------------- |
|[collect](#Collect)|Make 1 or more copies of an input stream applying TQL expressions as desired|
|[copy](#copy)|Make 1 or more copies of an input stream applying TQL expressions as desired|
|[devNull](#DevNull)|Consumes data from an input stream|
|[filter](#filter)|Filters a data stream using an predicate|
|[generate](#Generate)|Create a data stream by mapping TQL expressions over stream of integer values|
|[group_by](#group-by)|Calculate aggregate functions by a combination of hashing over group keys and scanning sorted group keys|
|[hash_group_by](#Hash-Group-By)|Calculate aggregate functions by hashing over group keys|
|[hash_join](#Hash-Join)|Inner equijoin of two data streams using a hash table for one input|
|[hash_full_outer_join](#Hash-Full-Outer-Join)|Perform a full outer join of two streams using hashing|
|[hash_left_outer_join](#Hash-Left-Outer-Join)|Perform an outer join of two streams using hashing|
|[hash_right_anti_semi_join](#Hash-Right-Anti-Semi-Join)|Perform an anti-semi join (NOT EXISTS/NOT IN) of two streams using hashing|
|[hash_right_outer_join](#Hash-Right-Outer-Join)|Perform an outer join of two streams using hashing|
|[hash_right_semi_join](#Hash-Right-Semi-Join)|Perform an semi join (EXISTS/IN) of two streams using hashing|
|[map](#Map)|Read data from the Hadoop Map/Reduce framework.|
|merge_join|Inner equijoin of two sorted data streams using merging|
|[print](#Print)|Send a number of records from a stream to standard output|
|[read](#Read)|Read and parse data from an HDFS or local filesystem|
|reduce|Read reduce input in a dataflow reduce task|
|[sort](#Sort)|Sort a data stream on a given set of fields|
|[sort_group_by](#Sort-Group-By)|Calculate aggregate functions of a sorted (or grouped) input stream|
|sort_merge|Merge sorted data streams in a sort preserving way|
|unpivot|TODO|
|[switch](#Switch)|Branches a data stream based on an INTEGER valued routing function|
|[union_all](#union_all)|Unordered merge of multiple data streams without performing deduplication|
|[write](#Write)|Write data to an HDFS or local filesystem|

### Collect 
The collect operator is used on the terminating side of a change in the number of partitions.   If the collector is not sequential then the upstream operator must be a partitioner.

#### Arguments 
* ```sortKey``` is a sort key to specify that the collect should be a sort merge of upstream partitions.  If no sortKeys are specified the collector is nondeterministic with respect ordering of its output.

Example 1) 
A nondeterministic sequential collection of parallel operators.
```
$ ads-df --partitions 2 --file - <<EOF
> g = generate[output="PARTITIONCOUNT * RECORDCOUNT + PARTITION AS a", limit=5];
c = collect[sequential="true"];
s = sort[key="a", sequential="true"];
p = print[limit=10, sequential="true"];
d = devNull[sequential="true"];
g -> c;
c -> s;
s -> p;
p -> d;
> EOF
0
1
2
3
4
5
6
7
8
9
```
Example 2) 
A sort merge sequential collection of parallel operators.
```
$ ads-df --partitions 2 --file - <<EOF
> g = generate[output="PARTITIONCOUNT * RECORDCOUNT + PARTITION AS a", limit=5];
c = collect[sortKey="a", sequential="true"];
p = print[limit=10, sequential="true"];
d = devNull[sequential="true"];
g -> c;
c -> p;
p -> d;
> EOF
0
1
2
3
4
5
6
7
8
9
```

### Copy 
The copy operator is used to create forks in a dataflow.  The ```output``` argument of the copy operator is a select list that determines the format of a copy.  The number of output argument specifications must equal the number of output arrows of the operator in the graph.  It may be useful to use the copy operator with only a single output in those cases where one only wishes to create new fields or project out existing fields from a stream.

#### Arguments 
* ```output``` is an select list specifying the fields to be written to a particular copy of the stream.  The record alias for the input is ```input```.

Example 1) 
The copy operator appends a new field to an existing record stream.  This uses the record alias ```input``` to glob all of the input fields of the source.

```
$ ads-df --file - <<EOF
> g = generate[output="RECORDCOUNT AS a", numRecords=10];
square_of_a = copy[output="input.*, a*a AS square_of_a"];
g -> square_of_a;
p = print[limit=10];
square_of_a -> p;
devNull[];
p -> devNull;
> EOF
0	0
1	1
2	4
3	9
4	16
5	25
6	36
7	49
8	64
9	81
```

Example 2) 
Make multiple copies of an input stream.  Note that the number of output arrows from the copy operator should equal the number of output arguments provided.  The output argument associated with a given arrow is determined by the position of the argument in the operator argument list and the declared order of the output arrow of the operator.

```
$ ads-df --file - <<EOF
> g = generate[output="RECORDCOUNT AS a, RECORDCOUNT AS b", numRecords=10];
square_of_a_cube_of_b = copy[output="a, a*a AS square_of_a", output="b, b*b*b AS cube_of_b"];
g -> square_of_a_cube_of_b;
p1 = print[];
p2 = print[];
square_of_a_cube_of_b->p1;
square_of_a_cube_of_b->p2;
d1 = devNull[];
p1 -> d1;
d2 = devNull[];
p2 -> d2;
> EOF
0	0
1	1
2	4
3	9
4	16
0	0
1	1
2	8
3	27
4	64
```

### DevNull  

The devNull operator simply consumes a data stream.  It has no arguments.

### Filter 
The filter operator removes records that do not obey an predicate (i.e. a WHERE clause).  It optionally implements a limit on the number of records that are output from the operator (LIMIT or TOP functionality).

#### Arguments 
* ```limit``` specifies a maximum number of records to be output from the operator.  Default is there is no limit.
* ```where``` specifies a predicate that records output from the operator must obey.

Example 1)
A filter operator with a ```where``` predicate:

```
$ ads-df --file - <<EOF
> g = generate[output="RECORDCOUNT AS a", limit=115];
f = filter[where="a>100"];
p = print[limit=20];
d = devNull[];
g -> f;
f -> p;
p -> d;
> EOF
101
102
103
104
105
106
107
108
109
110
111
112
113
114
```

Example 2)
A filter operator returning the first 10 records of a stream:

```
$ ads-df --file - <<EOF
> g = generate[output="RECORDCOUNT AS a", limit=115];
f = filter[limit=10];
p = print[limit=200];
d = devNull[];
g -> f;
f -> p;
p -> d;
> EOF
0
1
2
3
4
5
6
7
8
9
```

Example 3)
A filter operator that returns the first 10 records that obey a predicate:

```
$ ads-df --file - <<EOF
> g = generate[output="RECORDCOUNT AS a", limit=115];
f = filter[where="a>100", limit=10];
p = print[limit=20];
d = devNull[];
g -> f;
f -> p;
p -> d;
> EOF
101
102
103
104
105
106
107
108
109
110
```

### Generate 
The generate operator is used to synthesize data using TQL expressions.  The generate operator always has a single output but functions in two different modes depending on whether it has zero or one input.   If the generate operator has zero inputs then it creates a number of output records specified by the argument ```limit``` which has an INTEGER constant value.   If the generate operator has an input then ```limit``` is an non-negative INTEGER valued TQL expression which may reference the fields of the input and each input record is replicated ```limit``` number of times.  Each output record evaluates a list of TQL expressions that may reference the fields on an input record (if it exists), the value of a BIGINT valued loop counter variable ```RECORDCOUNT``` that varies from 0 to ```limit-1```, an INTEGER valued variable ```PARTITIONCOUNT``` giving the number of partitions in a parallel executed program and an INTEGER valued variable ```PARTITION``` giving the 0-based index of the partition of the operator.  In both cases, the select list is specified using the ```output``` argument.

Example 1)

This example creates 5 records, each with a BIGINT field named a and an INTEGER field named b:

```
$ ads-df --file - <<EOF 
> g = generate[output="RECORDCOUNT * 2 AS a, CAST(RECORDCOUNT AS INTEGER) AS b", limit=5];
p = print[limit=5];
d = devNull[];
g -> p;
p -> d;
> EOF
0	0
2	1
4	2
6	3
8	4
```

Example 2)

This example creates 5 records per partition, each with a BIGINT field named a:

```
$ ads-df --partitions 2 --file - <<EOF
> g = generate[output="PARTITIONCOUNT * RECORDCOUNT + PARTITION AS a", limit=5];
c = collect[sequential="true"];
p = print[limit=10, sequential="true"];
d = devNull[sequential="true"];
g -> c;
c -> p;
p -> d;
> EOF
0
2
4
6
8
1
3
5
7
9
```
Example 3)

This example creates a variable number of records per input, the output being an BIGINT field named a:

```
$ ads-df --file - <<EOF
> g1 = generate[output="CAST(RECORDCOUNT+1 AS INTEGER) AS numRecords", limit=3];
g2 = generate[output="numRecords + RECORDCOUNT AS a", limit="numRecords"];
p = print[limit=10];
d = devNull[];
g1 -> g2;
g2 -> p;
p -> d;
> EOF
1
2
3
3
4
5
```
### Group By 
The ```group_by``` calculates aggregate quantities using a combination of sorting and hashing algorithms.

#### Arguments 
* ```hashKey``` specifies a group by key that will be hashed.  Multiple keys may be specified.
* ```output``` is an select list that specifies the aggregate function expressions to be calculated.  Supported aggregate functions are ```SUM```, ```MAX``` and ```MIN```.
* ```sortKey``` specifies a group by key that is sorted.  Multiple keys may be specified.

Example 1)

Compute the SUM of and INTEGER quantity with a single sorted BIGINT group key and a single non-sorted BIGINT group key:

```
$ ads-df --file - <<EOF
> a = generate[program="RECORDCOUNT AS ignore, RECORDCOUNT/5 AS a, RECORDCOUNT % 2 AS b, CAST(RECORDCOUNT AS INTEGER) AS c", numRecords=23];
b = group_by[sortKey="a", hashKey="b", output="a, b, SUM(c) AS total"];
c = print[limit=10];
d = devNull[];
a -> b;
b -> c;
c -> d;
EOF
0	1	4
0	0	6
1	1	21
1	0	14
2	1	24
2	0	36
3	1	51
3	0	34
4	1	21
4	0	42
```

### Hash Group By 
The ```hash_group_by``` calculates aggregate quantities using a hash table algorithm.

#### Arguments 
* ```key``` specifies a group by key.  Multiple keys may be specified.
* ```output``` is an select list that specifies the aggregate function expressions to be calculated.  Supported aggregate functions are ```SUM```, ```MAX``` and ```MIN```.

Example 1)

Compute the SUM of an INTEGER quantity with a single BIGINT group key:

```
$ ads-df --file - <<EOF
> a = generate[program="RECORDCOUNT AS ignore, RECORDCOUNT/5 AS a, CAST(RECORDCOUNT AS INTEGER) AS b", limit=23];
b = hash_group_by[key="a", output="a, SUM(b) AS total"];
c = print[limit=10];
d = devNull[];
a -> b;
b -> c;
c -> d;
> EOF
1	35
3	85
2	60
0	10
4	63
```

### Hash Join 
The ```hash_join``` calculates an inner join between two inputs using a hash table algorithm.  The two inputs of the hash join have distinct roles and behavior with the operator.  The first input to the operator is the table input and the second input into the operator is the probe input.  The operator works by reading the entire table input and storing the result in a hash table; then the probe input is read and each record is matched against records in the hash table using the configured equijoin keys and the optional residual predicate.

#### Arguments 
* ```output``` is an select list specifying the fields to be written to a particular copy of the stream.  The record alias for the table input is ```table``` and the record alias for the probe input is ```probe```. 
* ```probeKey``` specifies an equijoin key for the probe input.  Multiple keys may be specified.
* ```tableKey``` specifies an equijoin key for the table input.  Multiple keys may be specified.
* ```where``` specifies an optional BOOLEAN residual predicate for the join.

### Hash Full Outer Join 
The ```hash_full_outer_join``` calculates a full outer join between two inputs using a hash table algorithm.  The two inputs of the hash join have distinct roles and behavior with the operator.  The first input to the operator is the table input and the second input into the operator is the probe input.  The operator works by reading the entire table input and storing the result in a hash table; then the probe input is read and each record is matched against records in the hash table using the configured equijoin keys and the optional residual predicate.  For each match between a probe input and a table input an output record is generated and an optional output transform is applied.  If there is no match found for a given table input, a single output is generated with NULL values for all fields of the probe input.  If there is no match found for a given probe input, a single output is generated with NULL values for all fields of the table input.

#### Arguments 
* ```output``` is an select list specifying the fields to be written to a particular copy of the stream.  The record alias for the table input is ```table``` and the record alias for the probe input is ```probe```. 
* ```probeKey``` specifies an equijoin key for the probe input.  Multiple keys may be specified.
* ```tableKey``` specifies an equijoin key for the table input.  Multiple keys may be specified.
* ```where``` specifies an optional BOOLEAN residual predicate for the join.

### Hash Left Outer Join 
The ```hash_left_outer_join``` calculates an outer join between two inputs using a hash table algorithm.  The two inputs of the hash join have distinct roles and behavior with the operator.  The first input to the operator is the table input and the second input into the operator is the probe input.  The operator works by reading the entire table input and storing the result in a hash table; then the probe input is read and each record is matched against records in the hash table using the configured equijoin keys and the optional residual predicate.  For each match between a probe input and a table input an output record is generated and an optional output transform is applied.  If there is no match found for a given table input, a single output is generated with NULL values for all fields of the probe input.

#### Arguments 
* ```output``` is an select list specifying the fields to be written to a particular copy of the stream.  The record alias for the table input is ```table``` and the record alias for the probe input is ```probe```. 
* ```probeKey``` specifies an equijoin key for the probe input.  Multiple keys may be specified.
* ```tableKey``` specifies an equijoin key for the table input.  Multiple keys may be specified.
* ```where``` specifies an optional BOOLEAN residual predicate for the join.

### Hash Right Anti Semi Join 
The ```hash_right_anti_semi_join``` calculates an inner join between two inputs using a hash table algorithm.  The two inputs of the hash join have distinct roles and behavior with the operator.  The first input to the operator is the table input and the second input into the operator is the probe input.  The operator works by reading the entire table input and storing the result in a hash table; then the probe input is read and each record is matched against records in the hash table using the configured equijoin keys and the optional residual predicate.  If there is a no matching record for a probe input, the probe input record is output applying an optional ```output``` transform.

#### Arguments 
* ```output``` is an select list specifying the fields to be written to a particular copy of the stream.  The record alias for the probe input is ```input```. Only fields from the probe input may be referenced in the output.
* ```probeKey``` specifies an equijoin key for the probe input.  Multiple keys may be specified.
* ```tableKey``` specifies an equijoin key for the table input.  Multiple keys may be specified.
* ```where``` specifies an optional BOOLEAN residual predicate for the join.

### Hash Right Outer Join 
The ```hash_right_outer_join``` calculates an outer join between two inputs using a hash table algorithm.  The two inputs of the hash join have distinct roles and behavior with the operator.  The first input to the operator is the table input and the second input into the operator is the probe input.  The operator works by reading the entire table input and storing the result in a hash table; then the probe input is read and each record is matched against records in the hash table using the configured equijoin keys and the optional residual predicate.  For each match between a probe input and a table input an output record is generated and an optional output transform is applied.  If there is no match found for a given probe input, a single output is generated with NULL values for all fields of the table input.

#### Arguments 
* ```output``` is an select list specifying the fields to be written to a particular copy of the stream.  The record alias for the table input is ```table``` and the record alias for the probe input is ```probe```. 
* ```probeKey``` specifies an equijoin key for the probe input.  Multiple keys may be specified.
* ```tableKey``` specifies an equijoin key for the table input.  Multiple keys may be specified.
* ```where``` specifies an optional BOOLEAN residual predicate for the join.

### Hash Right Semi Join 
The ```hash_right_semi_join``` calculates a semi join between two inputs using a hash table algorithm.  The two inputs of the hash join have distinct roles and behavior with the operator.  The first input to the operator is the table input and the second input into the operator is the probe input.  The operator works by reading the entire table input and storing the result in a hash table; then the probe input is read and each record is matched against records in the hash table using the configured equijoin keys and the optional residual predicate.  If there is a matching record for a probe input, the probe input is output applying an optional ```output``` transform.

#### Arguments 
* ```output``` is an select list specifying the fields to be written to a particular copy of the stream.  The record alias for the probe input is ```input```. Only the fields of the probe input may be referenced in the output.
* ```probeKey``` specifies an equijoin key for the probe input.  Multiple keys may be specified.
* ```tableKey``` specifies an equijoin key for the table input.  Multiple keys may be specified.
* ```where``` specifies an optional BOOLEAN residual predicate for the join.

### Map 
The map operator receives input from the Hadoop Map/Reduce framework.  It parses the data according to a specified TQL format and outputs the parsed records.  The map operator may only be used when executing Trecul within a Hadoop cluster.  The map operator will be fed data that lives in the input directory provided to the ads-df command line tool.  The number of mappers and the partitioning of data among the mappers will be determined by the Map Reduce framework using its standard input split logic.  

#### Arguments 
* ```format``` is the field definition of the records in the data file.  
* ```formatFile``` is a file containing the field definition of the records in the data file.  

### Print 
The print operator is used for debugging purposes and outputs a number of records (tab-delimited fields and newline delimited records) to standard output.  By default the print operator outputs 5 records but that number may be configured using the argument ```limit```.  The print operator may also be configured to print every ```N```<sup>th</sup> record by using the ```printFrequency``` argument.

#### Arguments 
* ```limit``` is an INTEGER value that sets the maximum number of records to print.  
* ```print``` is a TQL select list that tells the operator what to print.   The default is to print "input.*".  
* ```printFrequency``` is an INTEGER value that tells the operator print every ```N```<sup>th</sup> record.  
* ```where``` is a predicate that must be matched in order print a record.  

Example 1)

The following prints the first 5 records in a stream:

```p = print[];```

Example 2)

The following prints the first 20 records in a stream:

```p = print[limit=20];```

Example 3)

The following prints the 0th, 2nd and 4th records in a stream:

```p = print[limit=3, printFrequency=2];```

### Read 

The ```read``` operator scans files from local filesystems and HDFS filesystems.

#### Arguments 
* ```broadcast```s a boolean ("true"/"false") valued argument that indicates whether the named file is to be read and broadcast to all executing serials/partitions.  When this argument is set the file will be read from the invoking ads-df process regardless of whether the dataflow is run as a map reduce job.  This allows one to read from the local filesystem and make the contents of that file available on all cluster nodes.  A current limitation of the broadcast mechanism is that the file in question must fit into memory.  ```broadcast``` was introduced in Version 1.3 of ads-df.
* ```bucketed``` is a boolean ("true"/"false") valued argument that indicates whether the operator is reading from a serial organized parallel file.  If the value is true then it is assumed that the value of the ```file``` argument is a directory in the filesystem and that the data in the directory is organized in serials and a given partition of the operator will only read serials appropriate for that partition.  If the ```bucketed``` is false and the ```file``` argument is a file, then only that file will be read.  If the ```bucketed``` is false and the ```file``` argument is a directory, then all files in the directory will be read.  Default value is false.  TODO: Describe the file splitting logic that is applied in the non-bucketed case.
* ```file``` is the path to the file(s) to be read.  It is either a filesystem path or a file:// or hdfs:// URI.  This is a required argument.
* ```format``` is the field definition of the records in the data file.  
* ```formatFile``` is a file containing the field definition of the records in the data file.  
* ```mode``` is either "binary" or "text".  Binary mode files are in a Trecul specific binary file format.  Text files are assumed to have tab-delimited fields and newline delimited records.

### Sort 
The ```sort``` sorts a data stream on a configured set of keys.  

#### Arguments 
* ```key``` specifies a sort key.  Multiple keys may be specified.  LIMITATION: ASC and DESC sorts were Added in Version 1.6.7.  Prior to that all sorts were ascending.
* ```memory``` is an INTEGER argument specifying the amount of memory in bytes to be used for sort runs.  Default is 128MB.  Added Version 1.6.2.
* ```presorted``` specifies a sort key on which the data stream is already sorted.  The output will preserve the presorted key sort order and refine it by sorting on additional ```key``` arguments.  Multiple presorted keys may be specified.  LIMITATION: ASC and DESC sorts were Added in Version 1.6.7.  Prior to that all sorts were ascending.
* ```tempdir``` is a directory that will be used to write temporary files when the sort exceeds available memory.  Default is to use the directory /ghostcache/hadoop/temp if it exists and /a/tmp if it doesn't.  If no temporary directory exists the operator will not fail if the sort does not spill sort runs.

Example 1)

Sort a data stream on a single BIGINT key:

```
$ ads-df --file - <<EOF
> a = generate[program="RECORDCOUNT AS ignore, 100000-RECORDCOUNT/5 AS a, CAST(RECORDCOUNT AS INTEGER) AS b", limit=23];
b = sort[key="a"];
c = sort_group_by[key="a", output="a, SUM(b) AS total"];
d = print[limit=10];
e = devNull[];
a -> b;
b -> c;
c -> d;
d -> e;
> EOF
99996	63
99997	85
99998	60
99999	35
100000	10
```

### Sort Group By 
The ```sort_group_by``` calculates aggregate quantities of a sorted (grouped) data stream.  The operator assumes the data is already sorted on the group keys.

#### Arguments 
* ```key``` specifies a group by key.  Multiple keys may be specified.
* ```output``` is an select list that specifies the aggregate function expressions to be calculated.  Supported aggregate functions are ```SUM```, ```MAX``` and ```MIN```.

Example 1)

Compute the SUM of and INTEGER quantity with a single BIGINT group key:

```
$ ads-df --file - <<EOF
> a = generate[program="RECORDCOUNT AS ignore, RECORDCOUNT/5 AS a, CAST(RECORDCOUNT AS INTEGER) AS b", limit=23];
b = sort_group_by[key="a", output="a, SUM(b) AS total"];
c = print[limit=10];
d = devNull[];
a -> b;
b -> c;
c -> d;
> EOF
0	10
1	35
2	60
3	85
4	63
```

### Switch 
The switch operator is used to create forks in a dataflow.  The ```on``` argument of the switch operator is an INTEGER valued expression that determines the output port to which a record will be sent.  The switch operator evaluates the ```on``` expression for every input record, takes the expression result modulo the number of outputs and writes the input record to the corresponding output port. Indexing of output ports is 0-based.

#### Arguments 
* ```on``` is an INTEGER valued Trecul expression that determines the output port for each input record.

Example 1) 
The switch operator routes all records with the field ```a``` an even value to the 0-th port and those with an odd value to the 1st port.

```
$ ads-df --file - <<EOF
> g = generate[output="CAST(RECORDCOUNT AS INTEGER) AS a", limit=10];
route = switch[on="a % 2"];
g -> route;
c1 = copy[output="a, '0th port' AS tag"];
route -> c1;
p1 = print[];
c1 -> p1;
d1 = devNull[];
p1 -> d1;
c2 = copy[output="a, '1st port' AS tag"];
route -> c2;
p2 = print[];
c2 -> p2;
d2 = devNull[];
p2 -> d2;
> EOF
0	0th port
2	0th port
4	0th port
6	0th port
8	0th port
1	1st port
3	1st port
5	1st port
7	1st port
9	1st port
```

### union_all 
The ```union_all``` operator performs an unordered merge of multiple input stream.  The inputs are assumed to have the same data format.  By default, the union_all operator is a non-deterministic merge of its input streams.  If the ```concatenate``` argument is set then the operator will read and output its input streams in port order.

#### Arguments 
* ```concatenate``` is a boolean argument that implements the behavior concatenating rather than interleaving input data streams.

#### Notes 
1. When using the ```concatenate``` argument is set, the operator may force buffering on inputs as each waits to be consumed.

### Write 
The write operator outputs a stream of records into an HDFS or local file system.  In the case of a write to an HDFS file system, the ```file``` argument specifies a directory in HDFS into which a serial structured file is stored.  The actual files written are serial files (serial_ddddd.gz) in the named directory.
#### Arguments 

* ```file``` is the output URI into which to write the file(s).
* ```format``` is a boolean argument that indicates that a format header should be written to each output file.  
* ```formatFile``` is a URI specifying a file into which a format header is written.  Note that for HDFS URI's the value of the argument is the actual filename to be written not just a directory.
* ```header``` is a boolean argument that indicates that a columnlist header should be written to each output file.  
* ```headerFile``` is a URI specifying a file into which a columnlist header is written.  Note that for HDFS URI's the value of the argument is the actual filename to be written not just a directory.
