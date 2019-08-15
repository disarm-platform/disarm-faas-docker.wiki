Welcome to the disarm-faas-docker wiki!

## Deploy from scratch:
1. Create a server with [Docker running](https://docs.docker.com/install/linux/docker-ce/ubuntu/#install-using-the-convenience-script)
1. `docker swarm init --advertise-addr [external IP]`
1. Clone this repo
1. Create network traefik with overlay driver: `docker network create -d overlay --attachable traefik-net`
1. `docker stack up -c traefik.docker-compose.yml rp`
1. Create secrets (`basic-auth-user` and `basic-auth-password`)
1. Deploy from 'stack templates'
1. Replace the Stack config from this repo
1. Change config and redeploy `rp`, to remove Traefik public dashboard (see `traefik.docker-compose.yml`)


## GCS VM
1. Firewall rule with ports: `tcp:2377; tcp:7946; udp:7946; udp:4789` [more info](https://gist.github.com/BretFisher/7233b7ecf14bc49eb47715bbeb2a2769)

## Add new worker
1. Get join token from manager with `docker swarm join-token worker`
2. Create new VM
3. Add `docker` network tag, to open firewall as above
4. Install Docker CE (e.g. [instructions here](https://www.itzgeek.com/how-tos/linux/debian/how-to-install-docker-on-debian-9.html))
5. Join to swarm with command from step 1.