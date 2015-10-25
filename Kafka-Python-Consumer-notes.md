1. SimpleConsumer.fetch_offsets is a dict that show the total offsets of each partition of the topic, while SimpleConsumer.offsets show the current offset of this consumer.

2. We can use SimpleConsumer.auto_offset_reset="smallest/largest" and then SimpleConsumer.reset_partition_offset(part-num) to help control the offset. Seek is another way.
We may use the consumer.provide_partition_info() to get which partition is this consumer consuming

3. auto_commit has a default timeout: 5 sec. To make it real-time, we can manually commit

4. SimpleConsumer.get_message() is used to get single msg, you can also set the timeout that it'll waiting for next msg. For more msg, we can use .get_messages(num). To get recent nth msges, we may first consumer.seek(-offset,2), then for msg in consumer.get_messages(offset):.... It works fine!
