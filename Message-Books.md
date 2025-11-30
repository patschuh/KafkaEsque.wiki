# Message Books -- _EXPERIMENTAL_
## How to create a Message Book
A Message Book is a folder containing potentially multiple files of messages.
Those files have to formated based on the following rules:
- The filename is the name of the topic in which they belong
- the file contents have to be csv similar to the format exported by Kafkaesque e.g:

````
"key","partition","timestamp","value"
"a","0","2018-11-06T17:11:52.919Z","a"
"b","0","2018-11-06T17:11:57.993Z","b"
"c","0","2018-11-06T17:12:02.684Z","c"
"c","0","2018-11-06T17:12:28.258Z","{
""a"":123,
""b"":""abc""
}"
````

- the partition column operates the same way the publisher does meaning -1 will use the default Kafka mechanism for partitioning
- the timestamp column is only used for ordering (nullsLast naturalOrder) and may be substituted by any string e.g:

```
"key","partition","timestamp","value"
"a","0","5","a"
"b","0","A","b"
"c","0","B","c"
"c","0","Random Text","{
""a"":123,
""b"":""abc""
}"
```

- Message Books support content randomization in keys and values with placeholders "${identification:type}"
  -  Currently the following types are supported
     - UUID
     - RANDOM_INT_OF_LENGTH_XX (Added in 2.9.6)
       - ${my_int1:RANDOM_INT_OF_LENGTH_4}  -> would be replaced with a 4 digit int (3269 for example) in all occurrences.

```
"key","partition","timestamp","value"
"${key:UUID}","0","5","${value:UUID}"
"${test3:UUID}","0","A","${test2:UUID}"
"${test1:UUID}","0","B","${test1:UUID}"
"${test1:UUID}","0","Random Text","{
""a"":123,
""b"":""${test1:UUID}""
}"
```

## Playing a Message Book
KafkaEsque conatins an option `Play Message Book` in the `Experimental` menu, choosing a folder matching the above criteria will be "played" into the currently selected cluster
- every placeholder with the same identification over all files in a Message Book will be replaced with same randomly generated value
- Messages will be ordered based on the timestamp column over all topics and then sequentially produced