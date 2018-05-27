## Swarm mode
True native clustering of docker engines called a **swarm**. Docker engines in a swarm are running in **swarm mode**.

It consists of one or more **worker nodes** and one or more **manager nodes**. Manager nodes look after the state of the cluster, managing membership and task delegation of worker nodes. They are H/A and it is recommended to have an odd number of them: 3-5. Only one is a leader.

The **Raft Consensus Algorithm** is used by the manager nodes to manage the global cluster state.

Services require swarm mode to be activated. 

https://docs.docker.com/engine/swarm/
https://docs.docker.com/engine/swarm/key-concepts/
https://docs.docker.com/engine/swarm/raft/