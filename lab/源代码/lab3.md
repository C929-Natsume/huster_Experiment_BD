#### lab3
```sh
cd
cd ./neo4j-community-4.0.9/bin
./neo4j console
```
http://115.120.200.147:7474/
1. 
```cypher
MATCH (b:BusinessNode)
RETURN b.name , b.address
LIMIT 10;
```
2. 
```cypher
MATCH (u:UserNode {name: "John"})
RETURN u.userid , u.fans
LIMIT 10;
```
3. 
```cypher
MATCH (b:BusinessNode)-[:IN_CATEGORY]->(c:CategoryNode {category: "Zoos"})
RETURN b.name, b.address
LIMIT 10;
```
4. 
```cypher
MATCH (u:UserNode)
RETURN u.name, u.fans
ORDER BY toInteger(u.fans) DESC
LIMIT 10;
```
5. 
```cypher
MATCH (u:UserNode)-[:Review]->(r:ReviewNode)-[:Reviewed]->(b:BusinessNode {name: "Smashburger"})
RETURN u.name, u.userid
ORDER BY u.userid
LIMIT 10;
```
6. 
```cypher
MATCH (b:BusinessNode)
WHERE toInteger(b.reviewcount) > 200 AND toFloat(b.stars) >= 4.5
RETURN b.name, b.stars, b.reviewcount
ORDER BY toFloat(b.stars) DESC, toInteger(b.reviewcount) DESC
LIMIT 10;
```
7. 
```cypher
MATCH (b:BusinessNode)-[:IN_CITY]->(c:CityNode)
RETURN c.city AS city, COUNT(b) AS business_count
ORDER BY business_count DESC
LIMIT 10;
```
8. 
```cypher
MATCH (u:UserNode)-[:Review]->(r:ReviewNode)
WITH u, COUNT(r) AS review_count
WHERE review_count > 20
RETURN u.name, review_count
LIMIT 10;
```
9. 
```cypher
MATCH (u:UserNode {userid: "e5ox2WnVBMXS33oH8Q45og"})-[:Review]->(:ReviewNode)-[:Reviewed]->(b:BusinessNode)-[:IN_CATEGORY]->(c:CategoryNode)
RETURN u.name AS user_name, COLLECT(DISTINCT c.category) AS categories;
```
10. 
```cypher
MATCH (b:BusinessNode)<-[:Reviewed]-(r:ReviewNode)
WHERE r.stars IS NOT NULL
WITH b,
    COUNT(r) AS reviewCount,
    AVG(toFloat(r.stars)) AS rawAvgScore
ORDER BY reviewCount DESC
LIMIT 10
RETURN b.name AS businessName, reviewCount, ROUND(rawAvgScore * 100) / 100 AS avgScore
ORDER BY avgScore DESC
```
11. 
```cypher
MATCH (u1:UserNode {userid: "AzhP6wwftNzFqVOc2uD6IQ"})
MATCH (u2:UserNode {userid: "3TJcP0stfxjWGsLuGQgQdg"})
MATCH path = shortestPath((u1)-[:HasFriend*..10]-(u2))
RETURN length(path);
```
12. 
```cypher
MATCH (r:ReviewNode {reviewid: "fdiNeiN_hoCxCMy2wTRW9g"})-[:Reviewed]->(b:BusinessNode)
RETURN b
```

```txt
Started streaming 1 records after 1 ms and completed after 6777 ms.
```

```sql
var review = db.review.findOne(
  { review_id: "fdiNeiN_hoCxCMy2wTRW9g" },
  { business_id: 1, _id: 0 }
)
db.business.find(
  { business_id: review.business_id }
)
```

```json
{
	"queryPlanner" : {
		"plannerVersion" : 1,
		"namespace" : "yelp.business",
		"indexFilterSet" : false,
		"parsedQuery" : {
			"business_id" : {
				"$eq" : "eU_713ec6fTGNO4BegRaww"
			}
		},
		"winningPlan" : {
			"stage" : "COLLSCAN",
			"filter" : {
				"business_id" : {
					"$eq" : "eU_713ec6fTGNO4BegRaww"
				}
			},
			"direction" : "forward"
		},
		"rejectedPlans" : [ ]
	},
	"executionStats" : {
		"executionSuccess" : true,
		"nReturned" : 1,
		"executionTimeMillis" : 66,
		"totalKeysExamined" : 0,
		"totalDocsExamined" : 192609,
		"executionStages" : {
			"stage" : "COLLSCAN",
			"filter" : {
				"business_id" : {
					"$eq" : "eU_713ec6fTGNO4BegRaww"
				}
			},
			"nReturned" : 1,
			"executionTimeMillisEstimate" : 3,
			"works" : 192611,
			"advanced" : 1,
			"needTime" : 192609,
			"needYield" : 0,
			"saveState" : 192,
			"restoreState" : 192,
			"isEOF" : 1,
			"direction" : "forward",
			"docsExamined" : 192609
		}
	},
	"serverInfo" : {
		"host" : "ecs-f7f9",
		"port" : 27017,
		"version" : "4.4.29",
		"gitVersion" : "f4dda329a99811c707eb06d05ad023599f9be263"
	},
	"ok" : 1
}
```
13. 
```cypher
MATCH (u:UserNode)-[:Review]->(r:ReviewNode)-[:Reviewed]->(b:BusinessNode)
MATCH (b)-[:IN_CATEGORY]->(c:CategoryNode {category: "Food"})
MATCH (b)-[:IN_CITY]->(:CityNode {city: "Phoenix"})
WITH b, 
    COUNT(DISTINCT u) AS reviewer_count,
    SUM((toFloat(u.fans) * 0.9 + toFloat(u.useful) * 0.2 + toFloat(u.funny) * 0.2 + toFloat(u.cool) * 0.2) * toFloat(r.stars)) AS weighted_sum,
    SUM(toFloat(u.fans) * 0.9 + toFloat(u.useful) * 0.2 + toFloat(u.funny) * 0.2 + toFloat(u.cool) * 0.2) AS weight_sum
WHERE reviewer_count >= 100
RETURN b.name AS business_name, b.address, reviewer_count, weighted_sum / weight_sum AS weighted_score
ORDER BY weighted_score DESC
LIMIT 10;
```
14. 
```cypher
PROFILE
MATCH (target:UserNode {userid: "3TJcP0stfxjWGsLuGQgQdg"})
MATCH (target)-[:HasFriend]->(friend:UserNode)
MATCH (friend)-[:Review]->(r:ReviewNode)-[:Reviewed]->(b:BusinessNode)
WHERE toFloat(r.stars) > 4.0
AND NOT EXISTS((target)-[:Review]->(:ReviewNode)-[:Reviewed]->(b))
WITH b, COUNT(DISTINCT friend) AS friend_count
RETURN b.name AS business_name, b.address, friend_count
ORDER BY friend_count DESC
LIMIT 25;

--索引
CREATE INDEX user_id_index FOR (u:UserNode) ON (u.userid);
CREATE INDEX review_stars_index FOR (r:ReviewNode) ON (r.stars);
CREATE INDEX business_name_index FOR (b:BusinessNode) ON (b.name);

PROFILE
MATCH (target:UserNode {userid: "3TJcP0stfxjWGsLuGQgQdg"})
MATCH (target)-[:HasFriend]->(friend:UserNode)
MATCH (friend)-[:Review]->(r:ReviewNode)-[:Reviewed]->(b:BusinessNode)
WHERE toFloat(r.stars) > 4.0
AND NOT EXISTS((target)-[:Review]->(:ReviewNode)-[:Reviewed]->(b))
WITH b, COUNT(DISTINCT friend) AS friend_count
RETURN b.name AS business_name, b.address, friend_count
ORDER BY friend_count DESC
LIMIT 25;
```