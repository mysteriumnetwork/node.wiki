[Running node as docker image](#running-node-as-docker-image)

[What are system requirements to run a node](#node-system-requirements)

## Running node as docker image on Testnet

Ensure that You have the latest version:
```shell
# docker pull mysteriumnetwork/mysterium-node
```

Run node with openvpn service on port 1194
```shell
# docker run --cap-add NET_ADMIN --net host --publish "1194:1194" --name mysterium-node -d mysteriumnetwork/mysterium-node
```
