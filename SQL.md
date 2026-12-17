### Install client sql
```bash
docker exec -it ms-payroll-employees-post sh
apt update
apt install -y mysql-client
mysql -h ms-payroll-database -u payroll payroll -p
```

### Liste des networks
```bash
sudo docker network ls
```

Liste des IP par container :
```bash
sudo docker inspect -f '{{.Name}}{{range $name, $network := .NetworkSettings.Networks}}{{printf "\n  Réseau : %s | IP : %s" $name $network.IPAddress}}{{end}}{{printf "\n"}}' $(sudo docker ps -q)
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