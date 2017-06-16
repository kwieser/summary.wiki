# Docker
## Swarm
Aufbau nginx Container im Swarm: \
`docker service create --replicas 1 --name ngnix --network mynet --publish 80:80 nginx`