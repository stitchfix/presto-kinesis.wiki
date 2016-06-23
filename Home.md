# Presto Kinesis Connector

This is the StitchFix version of the presto-kinesis wiki.  This repository was cloned from [qubole/presto-kinesis](https://github.com/qubole/presto-kinesis).  We'll use this Wiki to document local updates and configuration.

Presto is made up of a series of connectors that allow it to work with multiple data sources (Hive being one of our primary ones here).  The Kinesis connector allows a Kinesis event stream to be used as a data source.  The Presto documentation contains a section that explains what is required to develop a connector: [Presto Dev Guide](https://prestodb.io/docs/current/develop.html).

## Changes in this version

The major change is to upgrade the connector to work with the latest version of Presto (now 0.147).  The original connector was developed at version 0.105 and the SPI has changed quite a bit.  Other changes include:
* Adding more unit tests, including creating a simple mock Kinesis client
* Fix bugs found from above, mostly resulting from the API upgrade
* Enable the other field decoders to be used with the JSON row decoder

