1. SimpleConsumer.fetch_offsets is a dict that show the total offsets of each partition of the topic, while SimpleConsumer.offsets show the current offset of this consumer.

2. We can use SimpleConsumer.auto_offset_reset="smallest/largest" and then SimpleConsumer.reset_partition_offset(part-num) to help control the offset. Seek is another way.
We may use the consumer.provide_partition_info() to get which partition is this consumer consuming

3. auto_commit has a default timeout: 5 sec. To make it real-time, we can manually commit
