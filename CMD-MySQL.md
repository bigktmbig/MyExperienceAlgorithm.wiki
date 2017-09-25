* start run mysql command line: `->cd E:\xampp\mysql\bin`
* connect to mysql: `->mysql -h localhost -u root -p `
* show all db: `->show databases;`
* use db(db name: 'bigdb'): `->use bigdb;`
* show all tables: `->show tables;`
* show record with id = 8: `select * from user where id=8;`
* update table user with type = 3: `update user set type=3 where id=8;`
* show struct of table: `describe [table_name](user)`