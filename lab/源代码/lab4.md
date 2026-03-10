#### lab4
1. 
```cypher
MATCH (p:Person {person_id: "5840"})-[:follows]->(first_degree:Person)-[:follows]->(second_degree:Person)
RETURN DISTINCT second_degree.person_id AS person_id
ORDER BY second_degree.person_id ASC;
```
```bash
$ scp "D:\export.csv" root@113.44.37.203:/root/

sudo cp /root/export.csv /var/lib/mysql-files/
sudo chmod 644 /var/lib/mysql-files/export.csv
```
```sql
USE Ecommerce;

CREATE TEMPORARY TABLE temp_neo4j_users (
    person_id VARCHAR(50)
);

LOAD DATA INFILE '/var/lib/mysql-files/export.csv'
INTO TABLE temp_neo4j_users
FIELDS TERMINATED BY ','
ENCLOSED BY '"'
LINES TERMINATED BY '\n'
IGNORE 1 ROWS;

SELECT 
    t.person_id,
    c.customer_id
FROM temp_neo4j_users t
LEFT JOIN Customer c ON t.person_id = c.person_id
ORDER BY CAST(t.person_id AS UNSIGNED) ASC;
```