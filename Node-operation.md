[Running node as docker image](#running-node-as-docker-image)

[What are system requirements to run a node](#node-system-requirements)

## Running node as docker image on Testnet

ensure what You have the latest version 
```shell
# docker pull mysteriumnetwork/mysterium-node
```

```shell
# docker run --cap-add NET_ADMIN --net host --publish "1194:1194" --name mysterium-node -d mysteriumnetwork/mysterium-node:latest
```
