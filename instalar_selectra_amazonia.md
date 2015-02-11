
```sql
sysnetw:/var/www/selectra/includes/bbdd# echo "CREATE DATABASE selectrax DEFAULT COLLATE utf8_spanish_ci;" | mysql -u root -p mysql
Enter password: 
ERROR 1045 (28000): Access denied for user 'root'@'localhost' (using password: YES)
sysnetw:/var/www/selectra/includes/bbdd# echo "CREATE DATABASE selectrax DEFAULT COLLATE utf8_spanish_ci;" | mysql -u root -p mysql
Enter password: 
sysnetw:/var/www/selectra/includes/bbdd# echo "CREATE DATABASE selectraconfx DEFAULT COLLATE utf8_spanish_ci;" | mysql -u root -p mysql
Enter password: 
sysnetw:/var/www/selectra/includes/bbdd# echo "CREATE DATABASE selectra_haciendax DEFAULT COLLATE utf8_spanish_ci;" | mysql -u root -p mysql
Enter password: 
sysnetw:/var/www/selectra/includes/bbdd# echo "CREATE DATABASE selectrafacturacion DEFAULT COLLATE utf8_spanish_ci;" | mysql -u root -p mysql
Enter password: 
sysnetw:/var/www/selectra/includes/bbdd# mysql -u root -p selectraconfx < selectraconfx.sql 
```

sysnetw:/var/www/selectra/includes/bbdd# mysql -u root -p selectraconfx < selectraconfx.sql 
Enter password: 
sysnetw:/var/www/selectra/includes/bbdd# mysql -u root -p selectrax < selectrax.sql 
Enter password: 
sysnetw:/var/www/selectra/includes/bbdd# mysql -u root -p selectra_haciendax < selectra_haciendax.sql 
Enter password: 
sysnetw:/var/www/selectra/includes/bbdd# 
sysnetw:/var/www/selectra/includes/bbdd# sysnetw:/var/www/selectra/includes/bbdd# 
sysnetw:/var/www/selectra/includes/bbdd# echo "CREATE DATABASE selectraformulacionx DEFAULT COLLATE utf8_spanish_ci;" | mysql -u root -p mysql
Enter password: 
sysnetw:/var/www/selectra/includes/bbdd# mysql -u root -p selectraformulacionx < selectraformulacionx.sql Enter password: 
sysnetw:/var/www/selectra/includes/bbdd#