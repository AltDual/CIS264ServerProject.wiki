0. (Everyone can) get an 511 open data API

1. Reasearch how we can run python scripts on a browser  
Potentially using PyScript

2. Modify the encoder.py file in the json library so that the output temp.json containing the live data can be more compact and take less memory space

3. Implement an algorithm that identifies the dormant buses waiting on the two end points, so that we do not consider these data in our modal.

4. Develop an algorithm that lookup the data in temp.json  
input: stopID that the user board the bus, and the buses currently running  
output: time for the bus to arrive at that stop, based on historical data  
  
  
**What we have now:**

## CoordDis.py
purpose: calculate the distance from the origin to each point  
input: a json file containing the points that form the entire bus route  
output: a numpy array so that given the index of the point we know how far the point is away from the origin  
  
arr[direction][index][latlon]  
direction is either 0 or 1  
index depends on the number of points  
latlon: 0 is latitude, 1 is longitude  

## StopCleaner.py  
purpose: present bus stops in order  
input: a json file containing all the bus stops of 250 out of order.  
output: a numpy array showing bus stops in the correct sequence  

## haversine.py  
contains a function to calculate the distance between two points on earth  

## Collecting real-time data  
intervaltest.py (use 511 open API, faster than SamTrans Live Map API)  
fetchBus.py (deprecated, uses SamTrans Live Map API)  
