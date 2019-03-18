# Experiments:
## MongoDB With no Partition:
When there is no partition in monogo db, the data sent to the primary node will be replicated on all other nodes in a cluster. 

## MongoDB With Partition: 
To create a network partition, iptables command is used to drop listening data on port 27017.

`sudo iptables -A INPUT -j DROP -p tcp --destination-port 27017 `
After the Network partition, the primary node becomes unavailable and mongo db elected a new primary. During partition, a write is successful until master node realized it has demoted. But that write is not available in db since the master has come up and the writes to new master will be av
