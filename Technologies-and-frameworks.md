[Home](Home)

Let's try to put together an overview of possible technologies and frameworks for data collection, analysis and visualization.  

# Open Source

## Dasling 
<https://github.com/dasling/dasling-FE>

### Short description

### Strong points
+ Distributed, hence some security by default
+ Talks MQTT

### Weak points
+ Small community :)
+ Not tested, not bug free

## Kairosdb
<https://code.google.com/p/kairosdb/>

### Short description
KairosDB is a fast distributed scalable time series database (Cassandra | HBase). SIngle node up to 40,000 data points data / sec. 

### Strong points
+ Fast !
+ REST support easy
+ Has UI
+ Community active

### Weak points
+ Probably not easy to get up and running (Roel, you should know guys that have experimented with setting up Cassandra).
+ Not easy to experiment with new views on the data, since it's NOSQL.
+ JAVA :)
+ MQTT support? (if we bridge, what with QoS support?)
+ REST support overkill?

##ThingSpeak
<https://github.com/iobridge/ThingSpeak>

### Short description

### Strong points

### Weak points

## homA
<https://github.com/binarybucks/homA>

### Short description

### Strong points

### Weak points

## FHEM
<http://fhem.de/fhem.html>

### Short description

### Strong points
+ Lots of interfaces to existing commercially available home automation HW
 
### Weak points
+ Has little DB interfaces (could be checked better)

# Closed source solutions

## Opensense
<http://open.sen.se/>

### Short description

### Strong points
+ Easy to set up
+ API documented
+ Control to with building block

### Weak points
+ Data ownership
+ External database

## Xively
<https://xively.com/>


### Short description

### Strong points
+ Easy to set up
+ API documented

### Weak points
+ Data ownership
+ External database