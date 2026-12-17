### Install client sql
```bash
docker exec -it ms-payroll-employees-post sh
apt update
apt install -y mysql-client
mysql -h ms-payroll-database -u payroll payroll -p
```
