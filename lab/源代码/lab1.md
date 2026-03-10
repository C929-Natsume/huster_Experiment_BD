#### lab1
```sh
mysql -u root -p
use test;
```

1. 
```sql
SELECT *
FROM business
WHERE JSON_EXTRACT(business_info, '$.city') = 'Nashville'
ORDER BY JSON_EXTRACT(business_info, '$.stars') DESC
LIMIT 5;
```
2. 
```sql
SELECT
JSON_KEYS(JSON_EXTRACT(business_info, '$.attributes')) as attr_keys,
JSON_LENGTH(JSON_KEYS(JSON_EXTRACT(business_info, '$.attributes'))) as attr_num
FROM business
WHERE JSON_EXTRACT(business_info, '$.state') = 'NJ'
ORDER BY attr_num DESC
LIMIT 5;
```
3. 
```sql
SELECT
JSON_EXTRACT(business_info, '$.name') as name,
JSON_EXTRACT(business_info, '$.stars') as stars,
JSON_EXTRACT(business_info, '$.hours') as hours,
JSON_EXTRACT(business_info, '$.latitude') as latitude,
JSON_TYPE(JSON_EXTRACT(business_info, '$.name')) as name_type,
JSON_TYPE(JSON_EXTRACT(business_info, '$.stars')) as stars_type,
JSON_TYPE(JSON_EXTRACT(business_info, '$.hours')) as hours_type,
JSON_TYPE(JSON_EXTRACT(business_info, '$.latitude')) as latitude_type
FROM business
ORDER BY JSON_EXTRACT(business_info, '$.name')
LIMIT 5;
```
4. 
```sql
SELECT
JSON_UNQUOTE(JSON_EXTRACT(business_info, '$.name')) as name,
JSON_UNQUOTE(JSON_EXTRACT(business_info, '$.city')) as city,
JSON_EXTRACT(business_info, '$.stars') as stars
FROM business
WHERE JSON_EXTRACT(business_info, '$.state') = 'CA'
AND JSON_EXTRACT(business_info, '$.attributes.BusinessAcceptsBitcoin') = 'True'
ORDER BY stars DESC, name ASC
LIMIT 20;
```
5. 
```sql
EXPLAIN FORMAT=JSON SELECT
  user_id,
  JSON_UNQUOTE(JSON_EXTRACT(user_info, '$.name')) as name
FROM user
WHERE JSON_EXTRACT(user_info, '$.fans') > 500
ORDER BY JSON_EXTRACT(user_info, '$.fans') DESC
LIMIT 10;
```

```json
{
  "query_block": {
    "select_id": 1,
    "cost_info": {
      "query_cost": "410700.27"
    },
    "ordering_operation": {
      "using_filesort": true,
      "table": {
        "table_name": "user",
        "access_type": "ALL",
        "rows_examined_per_scan": 1362193,
        "rows_produced_per_join": 1362193,
        "filtered": "100.00",
        "cost_info": {
          "read_cost": "274480.97",
          "eval_cost": "136219.30",
          "prefix_cost": "410700.27",
          "data_read_per_join": "155M"
        },
        "used_columns": [
          "user_id",
          "user_info"
        ],
        "attached_condition": "(json_extract(`test`.`user`.`user_info`,'$.fans') > 500)"
      }
    }
  }
} 
```

```sql
--建立索引
ALTER TABLE user
ADD INDEX fans_index((CAST(user_info->>'$.fans' AS UNSIGNED)));

--检查索引
SHOW INDEX FROM user;
```
```sql
EXPLAIN FORMAT=JSON SELECT
  user_id,
  JSON_UNQUOTE(JSON_EXTRACT(user_info, '$.name')) as name
FROM user
WHERE JSON_EXTRACT(user_info, '$.fans') > 500
ORDER BY JSON_EXTRACT(user_info, '$.fans') DESC
LIMIT 10;
```
```json
{
  "query_block": {
    "select_id": 1,
    "cost_info": {
      "query_cost": "349.23"
    },
    "ordering_operation": {
      "using_filesort": false,
      "table": {
        "table_name": "user",
        "access_type": "range",
        "possible_keys": [
          "fans_index"
        ],
        "key": "fans_index",
        "used_key_parts": [
          "cast(json_unquote(json_extract(`user_info`,_utf8mb4'$.fans')) as unsigned)"
        ],
        "key_length": "9",
        "rows_examined_per_scan": 291,
        "rows_produced_per_join": 291,
        "filtered": "100.00",
        "backward_index_scan": true,
        "cost_info": {
          "read_cost": "320.13",
          "eval_cost": "29.10",
          "prefix_cost": "349.23",
          "data_read_per_join": "36K"
        },
        "used_columns": [
          "user_id",
          "user_info",
          "cast(json_unquote(json_extract(`user_info`,_utf8mb4'$.fans')) as unsigned)"
        ],
        "attached_condition": "(cast(json_unquote(json_extract(`user_info`,_utf8mb4'$.fans')) as unsigned) > 500)"
      }
    }
  }
}
```

6. 
```sql
SELECT JSON_PRETTY(business_info) AS business_info
FROM business
WHERE business_id = '0i1BtBKOqL50E80CxuuFzA';

--更新
UPDATE business
SET business_info = JSON_SET(
    business_info,
    '$.attributes.CarParking', 'True',
    '$.hours.Sunday', '12:0-22:0', 
    '$.stars', 4.5
)
WHERE business_id = '0i1BtBKOqL50E80CxuuFzA';

SELECT JSON_PRETTY(business_info) AS business_info_after
FROM business
WHERE business_id ='0i1BtBKOqL50E80CxuuFzA';
```
7. 
```sql
INSERT INTO user (user_id, user_info)
SELECT 'test', user_info
FROM user
WHERE user_id = '-0e61wwZaELEiF3bIVpvSw';

UPDATE user
SET user_info = JSON_REMOVE(user_info, '$.cool', '$.funny')
WHERE user_id = 'test';

SELECT user_id, JSON_PRETTY(user_info) as user_info
FROM user
WHERE user_id = 'test';
```
8. 
```sql
SELECT state,
JSON_OBJECTAGG(city, city_count) AS city_occurrences
FROM (
    SELECT
    JSON_UNQUOTE(JSON_EXTRACT(business_info, '$.state')) AS state,
    JSON_UNQUOTE(JSON_EXTRACT(business_info, '$.city')) AS city,
    COUNT(*) AS city_count
    FROM business
    GROUP BY state, city
) AS city_counts
GROUP BY state
ORDER BY state;
```
9. 
```sql
SELECT JSON_TYPE(JSON_EXTRACT(business_info, '$.city')) AS city,
JSON_ARRAYAGG(
    NULLIF(TRIM(business_info->>'$.categories'), '')
) AS categories_array
FROM business
WHERE business_info->>'$.categories' IS NOT NULL
AND business_info->>'$.categories' != ''
GROUP BY city
LIMIT 5;
```
10. 
```sql
SELECT business_id,
JSON_UNQUOTE(JSON_EXTRACT(business_info, '$.name')) AS name,
JSON_UNQUOTE(JSON_EXTRACT(business_info, '$.address')) AS address,
JSON_EXTRACT(business_info, '$.stars') AS stars,
JSON_EXTRACT(business_info, '$.review_count') AS review_count
FROM business
WHERE
JSON_OVERLAPS(JSON_EXTRACT(business_info, '$.attributes'),JSON_OBJECT('RestaurantsDelivery', 'True','RestaurantsReservations', 'True','RestaurantsTakeOut', 'True'))
ORDER BY stars DESC, review_count DESC
LIMIT 20;
```
11. 
```sql
SELECT
JSON_UNQUOTE(JSON_EXTRACT(user_info, '$.name')) AS name,
JSON_EXTRACT(user_info, '$.funny') AS funny,
JSON_EXTRACT(user_info, '$.cool') AS cool,
JSON_EXTRACT(user_info, '$.useful') AS useful,
JSON_ARRAY(
    JSON_EXTRACT(user_info, '$.funny'),
    JSON_EXTRACT(user_info, '$.useful'),
    JSON_EXTRACT(user_info, '$.cool'),
    (JSON_EXTRACT(user_info, '$.funny') + JSON_EXTRACT(user_info, '$.useful') + JSON_EXTRACT(user_info, '$.cool'))
) AS funny_useful_cool_array
FROM user
WHERE JSON_EXTRACT(user_info, '$.fans') > 1000
LIMIT 10;
```
12. 
```sql
SELECT
JSON_MERGE_PRESERVE(
    b.business_info,
    JSON_OBJECT('tips', JSON_ARRAYAGG(t.tip_info))
) AS merged_info
FROM business b
JOIN tip t ON b.business_id = t.business_id
WHERE b.business_id = '-hWqt93mXwiPUmS12suf6w'
GROUP BY b.business_id;
```
13. 
```sql
SELECT b.business_id, j.name, j.stars, j.state, j.city, j.address
FROM business b,
JSON_TABLE(
    b.business_info,
    '$'
    COLUMNS (
        name VARCHAR(255) PATH '$.name',
        stars DECIMAL(3,1) PATH '$.stars',
        state VARCHAR(10) PATH '$.state',
        city VARCHAR(100) PATH '$.city',
        address VARCHAR(255) PATH '$.address'
    )
) AS j
ORDER BY b.business_id
LIMIT 10;
```