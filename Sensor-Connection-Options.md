# Sensor Connection Options
There are four connection parameters used to establish the necessary channels between a user's computer and a Livox lidar sensor. These four parameters are:
- Computer's IP Address (v4)
- Computer's Port Number for receiving Point Cloud Data
- Computer's Port Number for sending/receiving Commands to/from the Sensor
- Sensor's IP Address (v4)

There are two different connection methods that an OpenPyLivox object can use to establish a connection to a Livox lidar sensor. The first method, attempts to automatically detect a, ```sensor.auto_connect()``` and ```.connect()```


