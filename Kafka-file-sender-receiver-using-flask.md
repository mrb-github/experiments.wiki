Goal #1 : Simple sender, receiver using python.

from kafka import KafkaProducer
from kafka.errors import KafkaError
import sys
sys.stdout.write(' Hello world') ; sys.stdout.flush()

pip install kafka-python

Challenge: 
Traceback (most recent call last):
  File "kafka_producer.py", line 1, in <module>
    from kafka import KafkaProducer
ModuleNotFoundError: No module named 'kafka'