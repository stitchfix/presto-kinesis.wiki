# Connector Session Variables

In addition to the server configuration, the connector has several session variables exposed.  Many of these are the same variables defined in the configuration and when set will override the defaults given there.

## Variables Exposed by Connector

### Overview

All session variables have the `kinesis.` prefix and override default values set in the server's configuration.  To see a snapshot of your current session variables you can use:
```
   show session;
```

To set a session variable, use the `set session` command as in this example:
```
   set session kinesis.max_batches=1000;
```

CAVEAT: setting session variables does not seem to work well in SQL Workbench.  This works correctly in the Presto CLI and by using a Python program with PyHive.

### Variables

Following is a table of the session variables exposed by the connector:

|Property Name|Description|
|-------------|-----------|
|``kinesis.batch_size``| Record limit in a single `getRecords` call to Kinesis |
|``kinesis.max_batches``| Max number of calls to Kinesis per query |
|``kinesis.iter_from_timestamp``| Start reading stream from timestamp not trim horizon (oldest message) |
|``kinesis.iter_offset_seconds``| When `iter_from_timestamp` is true, automatically start reading `iter_offset_seconds` before current time|
|``kinesis.iter_start_timestamp``| When `iter_from_timestamp` is true, start reading from stream at this timestamp (in Presto format like 2000-01-01 00:00:00.000) |
|``kinesis.checkpoint-enabled``| Turns on DynamoDB based checkpointing |
|``kinesis.checkpoint_logical_name``| Logical name used to track checkpointing for the session |
|``kinesis.iteration_number``| Checkpoint iteration number |

These session variables have identical meaning to those described in the [Connector Configuration](https://github.com/stitchfix/presto-kinesis/wiki/Connector-Configuration) page.  Values set in the session will override those given in the server configuration for the duration of that session.

## Querying in a loop to get updated events

Rather than using the Dynamo DB based checkpointing, for repeated querying of the table to get the latest
events, use the session variable `kinesis.iter_start_timestamp` (with `kinesis.iter_from_timestamp` set to true which it is by default).  A loop might look like this:
* Set the starting timestamp
* Run query
* Based on the latest message timestamp returned from the query, set the starting timestamp for the next query
