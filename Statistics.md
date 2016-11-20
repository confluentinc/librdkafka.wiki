librdkafka optionally emits internal metrics every `statistics.interval.ms` if a `stats_cb` has been registered.
The stats are provided as a JSON object string.

**Note**: This page documents the metrics available in librdkafka master, some fields may be missing in older versions of librdkafka. 


## General structure

```
{
 <Top-level fields>
 "brokers": {
    <brokers fields>,
    "toppars": { <toppars fields> }
 },
 "topics": {
   <topic fields>,
   "partitions": {
     <partitions fields>
   }
 }
[, "cgrp": { <cgrp fields> } ]
}
```


*Note*: librdkafka makes use of the system's monotonic clock if one is available, else falls back to the system wall clock time. This clock is represented in number of microseconds since the unix epoch (1970).


## Top-level

Field | Type | Example | Description
----- | ---- | ------- | -----------
name | string | `"rdkafka#producer-1"` | Handle instance name
type | string | `"producer"` | Instance type (producer or consumer)
ts | int | 12345678912345 | librdkafka's internal monotonic clock (micro seconds)
replyq | int | | Number of ops waiting in queue for application to serve with rd_kafka_poll()
msg_cnt | int | | Current number of messages in instance queues
msg_size | int | | Current total size of messages in instance queues
msg_max | int | | Threshold: maximum number of messages allowed
msg_size_max | int | | Threshold: maximum total size of messages allowed
simple_cnt | int | | Internal tracking of legacy vs new consumer API state
brokers | object | | Dict of brokers, key is broker name, value is object. See **brokers** below
topics | object | | Dict of topics, key is topic name, value is object. See **topics** below
cgrp | object | | Consumer group metrics. See **cgrp** below

## brokers

Field | Type | Example | Description
----- | ---- | ------- | -----------
name | string | `"example.com:9092/13"` | Broker hostname, port and broker id
nodeid | int | 13 | Broker id (-1 for bootstraps)
state | string | | Broker state
stateage | int | | Time of last broker state change (librdkafka's clock) 
outbuf_cnt | int | | Number of requests awaiting transmission to broker
outbuf_msg_cnt | int | | Number of messages in outbuf_cnt
waitresp_cnt | int | | Number of requests in-flight to broker awaiting response
waitresp_msg_cnt | int | | Number of messages in waitresp_cnt
tx | int | | Total number of requests sent
txbytes | int | | Total number of bytes sent
txerrs | int | | Total number of transmission errors
txretries | int | | Total number of request retries
req_timeouts | int | | Total number of requests timed out
rx | int | | Total number of responses received
rxbytes | int | | Total number of bytes received
rxerrs | int | | Total number of receive errors
rxcorriderrs | int | | Total number of unmatched correlation ids in response (typically for timed out requests)
rxpartial | int | | Total number of partial messagesets received
zbuf_grow | int | | Total number of decompression buffer size increases
buf_grow | int | | Total number of buffer size increases
rtt | object | | Broker latency / round-trip time. See *Window stats* below
throttle | object | | Broker throttling time. See *Window stats* below
toppars | object | | Partitions handled by this broker handle. Key is "topic-partition". See *brokers.toppars* below


## Window stats

Rolling window statistics

Field | Type | Example | Description
----- | ---- | ------- | -----------
min | int | | Smallest value
max | int | | Largest value
avg | int | | Average value
sum | int | | Sum of values
cnt | int | | Number of value samples


## brokers.toppars

Field | Type | Example | Description
----- | ---- | ------- | -----------
topic | string | atopic | Topic name
partition | int | 3 | Partition id

## topics

Field | Type | Example | Description
----- | ---- | ------- | -----------
topic | string | atopic | Topic name
metadata_age | int | | Age of metadata from broker for this topic (milliseconds)
partitions | object | | Partitions dict, key is partition id. See **partitions** below.


## partitions

Field | Type | Example | Description
----- | ---- | ------- | -----------
partition | int | 3 | Partition Id (-1 for internal UA/UnAssigned partition)
leader | int | | Current leader broker id
desired | bool | | Partition is explicitly desired by application
unknown | bool | | Partition not seen in topic metadata from broker
msgq_cnt | int | | Number of messages waiting to be produced in first-level queue
msgq_bytes | int | | Number of bytes in msgq_bytes
xmit_msgq | int | | Number of messages ready to be produced in transmit queue
xmit_msgq_bytes | int | | Number of bytes in xmit_msgq
fetchq_cnt | int | | Number of pre-fetched messages in fetch queue
fetchq_size | int | | Bytes in fetchq
fetch_state | string | | Consumer fetch state for this partition
query_offset | int | | Current/Last logical offset query
next_offset | int | | Next offset to fetch
app_offset | int | | Offset of last message passed to application
stored_offset | int | | Offset to be committed
committed_offset | int | | Last committed offset
eof_offset | int | | Last PARTITION_EOF signaled offset
lo_offset | int | | Partition's low watermark offset on broker
hi_offset | int | | Partition's high watermark offset on broker
consumer_lag | int | | Difference between hi_offset - app_offset
txmsgs | int | | Total number of messages transmitted (produced)
txbytes | int | | Total number of bytes transmitted
msgs | int | | Total number of messages received (consumed)
rx_ver_drops | int | | Dropped outdated messages


## cgrp

Field | Type | Example | Description
----- | ---- | ------- | -----------
rebalance_age | int | | Time elapsed since last rebalance (assign or revoke)
rebalance_cnt | int | | Total number of rebalances (assign or revoke)
assignment_size | int | | Current assignment's partition count