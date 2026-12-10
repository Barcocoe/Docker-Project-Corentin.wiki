### Démarrage compose
```bash
sudo docker compose up -d
```
### Arrêt des containers
```bash
sudo docker stop $(sudo docker ps -a -q)
```
### Delete des volumes
```bash
sudo docker system prune --volumes
```
### Liste des networks
```bash
sudo docker network ls
```