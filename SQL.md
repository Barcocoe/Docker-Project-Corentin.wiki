### Get
```bash
curl -X GET localhost/api/v1/employees
```
### Post
```bash
curl -i -X POST localhost/api/v1/employees \
    -H "Content-type:application/json" \
    -d "{\"name\": \"Russel George\", \"role\": \"gardener\"}"
```
### Delete
```bash
curl -i -X DELETE localhost/api/v1/employees/1
```

### Voir les tables
```bash
SHOW tables;
```
Tout sélectionner dans la table employees
```bash
SELECT * FROM employees;
```

## Install client sql
-h : Container qui host la db
```bash
sudo docker exec -it ms-payroll-employees-post sh
apt update
apt install -y mysql-client
mysql -h ms-payroll-database -u payroll payroll -p
```
### Api-Gateway (Alpine)
```bash
sudo docker exec -it ms-payroll-api-gateway sh
apk update
apk add --no-cache mysql-client
```


