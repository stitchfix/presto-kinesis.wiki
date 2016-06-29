# Presto Kinesis Connector

This is the StitchFix update of the presto-kinesis wiki.  This repository was cloned from [qubole/presto-kinesis](https://github.com/qubole/presto-kinesis).  We'll use this Wiki to document local updates and configuration.

Presto is made up of a series of connectors that allow it to work with multiple data sources (Hive being one of our primary ones here).  The Kinesis connector allows a Kinesis event stream to be used as a data source.  The Presto documentation contains a section that explains what is required to develop a connector: [Presto Dev Guide](https://prestodb.io/docs/current/develop.html).

## Changes in this version

Git branch: upgrade-148

The major change is to upgrade the connector to work with the latest version of Presto (now 0.149).  The original connector was developed at version 0.105 and the SPI has changed quite a bit!  Additionally the
Amazon AWS SDK has changed (now on 1.11.x, was on 1.9.x when original connector was written).  Other changes besides the API upgrades include:
* Adding ability to read table definitions from Amazon S3 instead of just the local file
* Added more configurable shard iterator, and by default start iterating 24 hours before current time
* Adding more unit tests to verify read logic, including creating a simple mock Kinesis client
* Improve record reading logic in the record set class (original logic had several issues, including some queries that led to endless loops)
* Added more configuration properties, and exposed the session variables to Presto
* Enable the other field decoders to be used with the JSON row decoder

