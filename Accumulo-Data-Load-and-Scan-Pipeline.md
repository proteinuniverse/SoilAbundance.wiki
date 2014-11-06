### Accumulo Data Load and Scan Pipeline

The following is a PDF document showing the data flow (sorry - could not get Visio to make a PNG or JPEG file).
If you click the link and then click "View Raw" that will help you see the diagram and understand the data flow:
[Accumulo Pipeline](../blob/master/doc/SDF_Demo_Accumulo_Pipeline.pdf)

NOTES:
Assume you have a Datafile in CSV format and you want to load it into Accumulo.
Assume you have an Accumulo table that has been split across the tablet servers.

### Loading Data

The most efficient way to load data is to write a Hadoop MapReduce Job to read the Datafile into data "chunks" and each mapper will implement the CSV Loader that Dan and Shane have been working on. The mapper will write data to tablets and the Accumulo server should figure which tablet server to write to.

If a tablet uses all of it's memory or the tablet reaches it's timeout interval, the Accumulo server will perform a minor compaction by combining data from tablets and writing to hdfs. During the minor compaction, any iterators registered with the minor compaction will be applied and executed on the data.

After a timeout interval, the Accumulo server will perform a major compaction combining all the minor compacted files into major compacted files. Likewise, during the major compaction, any iterators registered with the major compaction will be applied and executed on the data.

In addition, the Bloom Filter, can be used to build a "quick lookup" for any scans to easily determine if data is in the major compacted file and if so, where.

### Scanning Data

The most efficient way to scan data is to write a Hadoop MapReduce Job to scan for data and reduce the results to the client. 

NOTE: If there is a scan iterators registered, they will be applied and executed on the data during the scan. The red arrow signifies that any scan iterators they will applied to tablet data that has not been minor compacted, applied to minor data that has not been major compacted, and the resulting data that returns from the major compacted data.