Following shows Hadoop map reduce ecosystem:

![hadoop_ecosystem](https://cloud.githubusercontent.com/assets/13399252/18800655/247bd056-81ac-11e6-947f-01c6e35db0db.png)

The core Hadoop project consists of a way to store data, known as the Hadoop Distributed File System, or HDFS, and a way to process the data, called MapReduce.

**Hadoop Distributed File System (HDFS)**

Files are stored in HDFS. When a file is uploaded into HDFS, it will be split into chunks, called *''block''*. The default size of each block is 64 MB. The last block of the file may be smaller than the default size. 