### Démarrage compose
```bash
sudo docker compose up -d
```

### Liste des networks
```bash
sudo docker network ls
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