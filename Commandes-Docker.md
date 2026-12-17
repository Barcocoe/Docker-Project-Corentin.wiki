### Démarrage compose
```bash
sudo docker compose up -d
```

### Liste des networks
```bash
sudo docker network ls
```

Liste des IP par container :
```bash
sudo docker inspect -f '{{.Name}}{{range $name, $network := .NetworkSettings.Networks}}{{printf "\n  Réseau : %s | IP : %s" $name $network.IPAddress}}{{end}}{{printf "\n"}}' $(sudo docker ps -q)
```
### Build un container
```bash
sudo docker compose build <microservice-name>
```
### Arrêt des containers
```bash
sudo docker stop $(sudo docker ps -a -q)
```

### Nettoyage docker
```bash
sudo docker system prune --volumes
```
Cette commande supprime :
- Les conteneurs arrêtés
- Les réseaux inutilisés
- Les images inutilisées
- Les volumes inutilisés

Supprime toutes les images 
```bash
sudo docker image prune -a
```
## Logs
```bash
docker compose logs -f <ms-name>
```
