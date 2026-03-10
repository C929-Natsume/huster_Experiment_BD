#### lab2
```sh
sudo systemctl start mongod
mongo admin -u username -p password
use yelp
```
1. 
```sql
db.review.find().skip(5).limit(5)
```
2.
```sql
db.business.find(
{
    city: "Las Vegas",
    "attributes.BusinessAcceptsCreditCards": "True"
}).limit(5)
```
3. 
```sql
db.user.find(
    {fans: {$gt: 1000}},
    {user_id: 1, name: 1, fans: 1, _id: 0}
).limit(10)
```
4. 
```sql
db.review.find(
    {stars: {$in: [3, 4, 5]}},
    {business_id: 1, stars: 1, useful: 1, text: 1, _id: 0}
).limit(10)
```
5. 
```sql
db.business.find(
    {
        review_count: {$gt: 1000},
        stars: {$gte: 4.5}
    },
    {name: 1,city: 1,address: 1, stars: 1,_id: 0}
).limit(10)
```
6. 
```sql
db.user.count()
db.user.explain("executionStats").count()
```

```json
{
	"queryPlanner" : {
		"plannerVersion" : 1,
		"namespace" : "yelp.user",
		"indexFilterSet" : false,
		"winningPlan" : {
			"stage" : "RECORD_STORE_FAST_COUNT"
		},
		"rejectedPlans" : [ ]
	},
	"executionStats" : {
		"executionSuccess" : true,
		"nReturned" : 0,
		"executionTimeMillis" : 0,
		"totalKeysExamined" : 0,
		"totalDocsExamined" : 0,
		"executionStages" : {
			"stage" : "RECORD_STORE_FAST_COUNT",
			"nReturned" : 0,
			"executionTimeMillisEstimate" : 0,
			"works" : 1,
			"advanced" : 0,
			"needTime" : 0,
			"needYield" : 0,
			"saveState" : 0,
			"restoreState" : 0,
			"isEOF" : 1,
			"nCounted" : 1637141,
			"nSkipped" : 0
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
7. 
```sql
db.user.find(
    {$or: [{fans: {$gt: 500}}, {review_count: {$gt: 1000}}]},
    {name: 1, fans: 1, review_count: 1, _id: 0}
).limit(5)
```
8. 
```sql
db.user.find(
    {friends: {$size: 50}},
    {name: 1, elite: 1, fans: 1, _id: 0} 
)
```
9. 
```sql
db.business.find({business_id: "zSpQmEBvRe3IhTUlMSA6HQ"}).explain("executionStats")
```
```json
{
	"queryPlanner" : {
		"plannerVersion" : 1,
		"namespace" : "yelp.business",
		"indexFilterSet" : false,
		"parsedQuery" : {
			"business_id" : {
				"$eq" : "zSpQmEBvRe3IhTUlMSA6HQ"
			}
		},
		"winningPlan" : {
			"stage" : "COLLSCAN",
			"filter" : {
				"business_id" : {
					"$eq" : "zSpQmEBvRe3IhTUlMSA6HQ"
				}
			},
			"direction" : "forward"
		},
		"rejectedPlans" : [ ]
	},
	"executionStats" : {
		"executionSuccess" : true,
		"nReturned" : 1,
		"executionTimeMillis" : 286,
		"totalKeysExamined" : 0,
		"totalDocsExamined" : 192609,
		"executionStages" : {
			"stage" : "COLLSCAN",
			"filter" : {
				"business_id" : {
					"$eq" : "zSpQmEBvRe3IhTUlMSA6HQ"
				}
			},
			"nReturned" : 1,
			"executionTimeMillisEstimate" : 39,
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

```sql
--创建business_id字段索引
db.business.createIndex({business_id: 1})
```

```sql
db.business.find({business_id: "zSpQmEBvRe3IhTUlMSA6HQ"}).explain("executionStats")
```

```json
{
	"queryPlanner" : {
		"plannerVersion" : 1,
		"namespace" : "yelp.business",
		"indexFilterSet" : false,
		"parsedQuery" : {
			"business_id" : {
				"$eq" : "zSpQmEBvRe3IhTUlMSA6HQ"
			}
		},
		"winningPlan" : {
			"stage" : "FETCH",
			"inputStage" : {
				"stage" : "IXSCAN",
				"keyPattern" : {
					"business_id" : 1
				},
				"indexName" : "business_id_1",
				"isMultiKey" : false,
				"multiKeyPaths" : {
					"business_id" : [ ]
				},
				"isUnique" : false,
				"isSparse" : false,
				"isPartial" : false,
				"indexVersion" : 2,
				"direction" : "forward",
				"indexBounds" : {
					"business_id" : [
						"[\"zSpQmEBvRe3IhTUlMSA6HQ\", \"zSpQmEBvRe3IhTUlMSA6HQ\"]"
					]
				}
			}
		},
		"rejectedPlans" : [ ]
	},
	"executionStats" : {
		"executionSuccess" : true,
		"nReturned" : 1,
		"executionTimeMillis" : 0,
		"totalKeysExamined" : 1,
		"totalDocsExamined" : 1,
		"executionStages" : {
			"stage" : "FETCH",
			"nReturned" : 1,
			"executionTimeMillisEstimate" : 0,
			"works" : 2,
			"advanced" : 1,
			"needTime" : 0,
			"needYield" : 0,
			"saveState" : 0,
			"restoreState" : 0,
			"isEOF" : 1,
			"docsExamined" : 1,
			"alreadyHasObj" : 0,
			"inputStage" : {
				"stage" : "IXSCAN",
				"nReturned" : 1,
				"executionTimeMillisEstimate" : 0,
				"works" : 2,
				"advanced" : 1,
				"needTime" : 0,
				"needYield" : 0,
				"saveState" : 0,
				"restoreState" : 0,
				"isEOF" : 1,
				"keyPattern" : {
					"business_id" : 1
				},
				"indexName" : "business_id_1",
				"isMultiKey" : false,
				"multiKeyPaths" : {
					"business_id" : [ ]
				},
				"isUnique" : false,
				"isSparse" : false,
				"isPartial" : false,
				"indexVersion" : 2,
				"direction" : "forward",
				"indexBounds" : {
					"business_id" : [
						"[\"zSpQmEBvRe3IhTUlMSA6HQ\", \"zSpQmEBvRe3IhTUlMSA6HQ\"]"
					]
				},
				"keysExamined" : 1,
				"seeks" : 1,
				"dupsTested" : 0,
				"dupsDropped" : 0
			}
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
10. 
```sql
db.business.aggregate([
    {$unwind: "$categories"},
    {
        $group: {
            _id: "$categories",
            business_count: {$sum: 1}
        }
    },
    {$sort: {count: -1}}
])
```
11. 
```sql
db.review.aggregate([{$limit: 500000}, {$out: "Subreview"}])

db.Subreview.createIndex({text: "text"})
db.Subreview.createIndex({cool: 1})

db.Subreview.find(
    {$text: {$search: "Chinese"}, cool: {$gte: 20}}
).sort({review_id: 1}).limit(5)
```
12. 
```sql
db.Subreview.aggregate([
    {$match: {cool: {$gt: 30}}},
    {
        $group: {
            _id: "$business_id",
            stars_avg: {$avg: "$stars"},
            total_cool: {$sum: "$cool"}
        }
    },
    {$sort: {_id: 1}},
    {$limit: 10}
]);
```
13. 
```sql
db.business.createIndex({loc: "2dsphere"})

const loc_1 = db.business.findOne(
    {business_id: "giC3pVVFxCRR89rApqklyw"},
    {loc: 1}
).loc

const loc_2 = db.business.findOne(
    {business_id: "42FdT6aerDE0EMReyr5jug"},
    {loc: 1}
).loc
```

```sql
db.business.find({
    $and: [
        {loc: {$geoWithin: {$centerSphere: [loc_1.coordinates, 2000/6378100]}}},
        {loc: {$geoWithin: {$centerSphere: [loc_2.coordinates, 2000/6378100]}}}
    ]},
    {name: 1,address: 1,stars: 1,_id: 0}
).sort({stars: -1}).limit(20).explain("executionStats")
```
```json
{
	"queryPlanner" : {
		"plannerVersion" : 1,
		"namespace" : "yelp.business",
		"indexFilterSet" : false,
		"parsedQuery" : {
			"$and" : [
				{
					"loc" : {
						"$geoWithin" : {
							"$centerSphere" : [
								[
									-111.977371,
									33.600071
								],
								0.00031357300763550273
							]
						}
					}
				},
				{
					"loc" : {
						"$geoWithin" : {
							"$centerSphere" : [
								[
									-111.977341,
									33.61119
								],
								0.00031357300763550273
							]
						}
					}
				}
			]
		},
		"winningPlan" : {
			"stage" : "PROJECTION_SIMPLE",
			"transformBy" : {
				"name" : 1,
				"address" : 1,
				"stars" : 1,
				"_id" : 0
			},
			"inputStage" : {
				"stage" : "SORT",
				"sortPattern" : {
					"stars" : -1
				},
				"memLimit" : 104857600,
				"limitAmount" : 20,
				"type" : "simple",
				"inputStage" : {
					"stage" : "FETCH",
					"filter" : {
						"$and" : [
							{
								"loc" : {
									"$geoWithin" : {
										"$centerSphere" : [
											[
												-111.977371,
												33.600071
											],
											0.00031357300763550273
										]
									}
								}
							},
							{
								"loc" : {
									"$geoWithin" : {
										"$centerSphere" : [
											[
												-111.977341,
												33.61119
											],
											0.00031357300763550273
										]
									}
								}
							}
						]
					},
					"inputStage" : {
						"stage" : "IXSCAN",
						"keyPattern" : {
							"loc" : "2dsphere"
						},
						"indexName" : "loc_2dsphere",
						"isMultiKey" : false,
						"multiKeyPaths" : {
							"loc" : [ ]
						},
						"isUnique" : false,
						"isSparse" : false,
						"isPartial" : false,
						"indexVersion" : 2,
						"direction" : "forward",
						"indexBounds" : {
							"loc" : [
								"[-8718968878589280256, -8718968878589280256]",
								"[-8706865454590722048, -8706865454590722048]",
								"[-8706795085846544384, -8706795085846544384]",
								"[-8706742309288411136, -8706742309288411136]",
								"[-8706739010753527808, -8706739010753527808]",
								"[-8706738448112812032, -8706738448112812032]",
								"[-8706738447039070208, -8706738447039070208]",
								"[-8706738447039070207, -8706738446502199297]",
								"[-8706738443817844736, -8706738443817844736]",
								"[-8706738443817844735, -8706738435227910145]",
								"[-8706738435227910143, -8706738434691039233]",
								"[-8706738434154168320, -8706738434154168320]",
								"[-8706738430932942848, -8706738430932942848]",
								"[-8706738426637975551, -8706738418048040961]",
								"[-8706738409458106368, -8706738409458106368]",
								"[-8706738409458106367, -8706738400868171777]",
								"[-8706738400868171775, -8706738392278237185]",
								"[-8706738392278237184, -8706738392278237184]",
								"[-8706738392278237183, -8706738357918498817]",
								"[-8706738357918498815, -8706738323558760449]",
								"[-8706738323558760447, -8706738289199022081]",
								"[-8706738272019152896, -8706738272019152896]",
								"[-8706738263429218303, -8706738254839283713]",
								"[-8706738254839283712, -8706738254839283712]",
								"[-8706738254839283711, -8706738220479545345]",
								"[-8706738220479545343, -8706738186119806977]",
								"[-8706738186119806976, -8706738186119806976]",
								"[-8706738186119806975, -8706738151760068609]",
								"[-8706738151760068607, -8706738117400330241]",
								"[-8706738117400330240, -8706738117400330240]",
								"[-8706738014321115135, -8706738005731180545]",
								"[-8706738005731180543, -8706737997141245953]",
								"[-8706737997141245952, -8706737997141245952]",
								"[-8706737997141245951, -8706737988551311361]",
								"[-8706737979961376768, -8706737979961376768]",
								"[-8706737968687087615, -8706737968150216705]",
								"[-8706737968150216704, -8706737968150216704]",
								"[-8706737967076474880, -8706737967076474880]",
								"[-8706737962781507584, -8706737962781507584]",
								"[-8706737911241900032, -8706737911241900032]",
								"[-8706583979614011392, -8706583979614011392]",
								"[-8705458079707168768, -8705458079707168768]",
								"[-8700954480079798272, -8700954480079798272]"
							]
						}
					}
				}
			}
		},
		"rejectedPlans" : [ ]
	},
	"executionStats" : {
		"executionSuccess" : true,
		"nReturned" : 20,
		"executionTimeMillis" : 4,
		"totalKeysExamined" : 558,
		"totalDocsExamined" : 543,
		"executionStages" : {
			"stage" : "PROJECTION_SIMPLE",
			"nReturned" : 20,
			"executionTimeMillisEstimate" : 0,
			"works" : 579,
			"advanced" : 20,
			"needTime" : 558,
			"needYield" : 0,
			"saveState" : 0,
			"restoreState" : 0,
			"isEOF" : 1,
			"transformBy" : {
				"name" : 1,
				"address" : 1,
				"stars" : 1,
				"_id" : 0
			},
			"inputStage" : {
				"stage" : "SORT",
				"nReturned" : 20,
				"executionTimeMillisEstimate" : 0,
				"works" : 579,
				"advanced" : 20,
				"needTime" : 558,
				"needYield" : 0,
				"saveState" : 0,
				"restoreState" : 0,
				"isEOF" : 1,
				"sortPattern" : {
					"stars" : -1
				},
				"memLimit" : 104857600,
				"limitAmount" : 20,
				"type" : "simple",
				"totalDataSizeSorted" : 407193,
				"usedDisk" : false,
				"inputStage" : {
					"stage" : "FETCH",
					"filter" : {
						"$and" : [
							{
								"loc" : {
									"$geoWithin" : {
										"$centerSphere" : [
											[
												-111.977371,
												33.600071
											],
											0.00031357300763550273
										]
									}
								}
							},
							{
								"loc" : {
									"$geoWithin" : {
										"$centerSphere" : [
											[
												-111.977341,
												33.61119
											],
											0.00031357300763550273
										]
									}
								}
							}
						]
					},
					"nReturned" : 478,
					"executionTimeMillisEstimate" : 0,
					"works" : 558,
					"advanced" : 478,
					"needTime" : 79,
					"needYield" : 0,
					"saveState" : 0,
					"restoreState" : 0,
					"isEOF" : 1,
					"docsExamined" : 543,
					"alreadyHasObj" : 0,
					"inputStage" : {
						"stage" : "IXSCAN",
						"nReturned" : 543,
						"executionTimeMillisEstimate" : 0,
						"works" : 558,
						"advanced" : 543,
						"needTime" : 14,
						"needYield" : 0,
						"saveState" : 0,
						"restoreState" : 0,
						"isEOF" : 1,
						"keyPattern" : {
							"loc" : "2dsphere"
						},
						"indexName" : "loc_2dsphere",
						"isMultiKey" : false,
						"multiKeyPaths" : {
							"loc" : [ ]
						},
						"isUnique" : false,
						"isSparse" : false,
						"isPartial" : false,
						"indexVersion" : 2,
						"direction" : "forward",
						"indexBounds" : {
							"loc" : [
								"[-8718968878589280256, -8718968878589280256]",
								"[-8706865454590722048, -8706865454590722048]",
								"[-8706795085846544384, -8706795085846544384]",
								"[-8706742309288411136, -8706742309288411136]",
								"[-8706739010753527808, -8706739010753527808]",
								"[-8706738448112812032, -8706738448112812032]",
								"[-8706738447039070208, -8706738447039070208]",
								"[-8706738447039070207, -8706738446502199297]",
								"[-8706738443817844736, -8706738443817844736]",
								"[-8706738443817844735, -8706738435227910145]",
								"[-8706738435227910143, -8706738434691039233]",
								"[-8706738434154168320, -8706738434154168320]",
								"[-8706738430932942848, -8706738430932942848]",
								"[-8706738426637975551, -8706738418048040961]",
								"[-8706738409458106368, -8706738409458106368]",
								"[-8706738409458106367, -8706738400868171777]",
								"[-8706738400868171775, -8706738392278237185]",
								"[-8706738392278237184, -8706738392278237184]",
								"[-8706738392278237183, -8706738357918498817]",
								"[-8706738357918498815, -8706738323558760449]",
								"[-8706738323558760447, -8706738289199022081]",
								"[-8706738272019152896, -8706738272019152896]",
								"[-8706738263429218303, -8706738254839283713]",
								"[-8706738254839283712, -8706738254839283712]",
								"[-8706738254839283711, -8706738220479545345]",
								"[-8706738220479545343, -8706738186119806977]",
								"[-8706738186119806976, -8706738186119806976]",
								"[-8706738186119806975, -8706738151760068609]",
								"[-8706738151760068607, -8706738117400330241]",
								"[-8706738117400330240, -8706738117400330240]",
								"[-8706738014321115135, -8706738005731180545]",
								"[-8706738005731180543, -8706737997141245953]",
								"[-8706737997141245952, -8706737997141245952]",
								"[-8706737997141245951, -8706737988551311361]",
								"[-8706737979961376768, -8706737979961376768]",
								"[-8706737968687087615, -8706737968150216705]",
								"[-8706737968150216704, -8706737968150216704]",
								"[-8706737967076474880, -8706737967076474880]",
								"[-8706737962781507584, -8706737962781507584]",
								"[-8706737911241900032, -8706737911241900032]",
								"[-8706583979614011392, -8706583979614011392]",
								"[-8705458079707168768, -8705458079707168768]",
								"[-8700954480079798272, -8700954480079798272]"
							]
						},
						"keysExamined" : 558,
						"seeks" : 15,
						"dupsTested" : 0,
						"dupsDropped" : 0
					}
				}
			}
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

```sql
db.business.find({
    $or: [
        {loc: {$geoWithin: {$centerSphere: [loc_1.coordinates, 2000/6378100]}}},
        {loc: {$geoWithin: {$centerSphere: [loc_2.coordinates, 2000/6378100]}}}
    ]},
    {name: 1,address: 1,stars: 1,_id: 0}
).sort({stars: -1}).limit(20).explain("executionStats")
```

```json
{
	"queryPlanner" : {
		"plannerVersion" : 1,
		"namespace" : "yelp.business",
		"indexFilterSet" : false,
		"parsedQuery" : {
			"$or" : [
				{
					"loc" : {
						"$geoWithin" : {
							"$centerSphere" : [
								[
									-111.977371,
									33.600071
								],
								0.00031357300763550273
							]
						}
					}
				},
				{
					"loc" : {
						"$geoWithin" : {
							"$centerSphere" : [
								[
									-111.977341,
									33.61119
								],
								0.00031357300763550273
							]
						}
					}
				}
			]
		},
		"winningPlan" : {
			"stage" : "SUBPLAN",
			"inputStage" : {
				"stage" : "PROJECTION_SIMPLE",
				"transformBy" : {
					"name" : 1,
					"address" : 1,
					"stars" : 1,
					"_id" : 0
				},
				"inputStage" : {
					"stage" : "SORT",
					"sortPattern" : {
						"stars" : -1
					},
					"memLimit" : 104857600,
					"limitAmount" : 20,
					"type" : "simple",
					"inputStage" : {
						"stage" : "FETCH",
						"filter" : {
							"$or" : [
								{
									"loc" : {
										"$geoWithin" : {
											"$centerSphere" : [
												[
													-111.977371,
													33.600071
												],
												0.00031357300763550273
											]
										}
									}
								},
								{
									"loc" : {
										"$geoWithin" : {
											"$centerSphere" : [
												[
													-111.977341,
													33.61119
												],
												0.00031357300763550273
											]
										}
									}
								}
							]
						},
						"inputStage" : {
							"stage" : "IXSCAN",
							"keyPattern" : {
								"loc" : "2dsphere"
							},
							"indexName" : "loc_2dsphere",
							"isMultiKey" : false,
							"multiKeyPaths" : {
								"loc" : [ ]
							},
							"isUnique" : false,
							"isSparse" : false,
							"isPartial" : false,
							"indexVersion" : 2,
							"direction" : "forward",
							"indexBounds" : {
								"loc" : [
									"[-8718968878589280256, -8718968878589280256]",
									"[-8706865454590722048, -8706865454590722048]",
									"[-8706795085846544384, -8706795085846544384]",
									"[-8706742309288411136, -8706742309288411136]",
									"[-8706739010753527808, -8706739010753527808]",
									"[-8706738993573658624, -8706738993573658624]",
									"[-8706738984983724031, -8706738976393789441]",
									"[-8706738976393789439, -8706738942034051073]",
									"[-8706738942034051072, -8706738942034051072]",
									"[-8706738735875620864, -8706738735875620864]",
									"[-8706738529717190656, -8706738529717190656]",
									"[-8706738529717190655, -8706738495357452289]",
									"[-8706738495357452287, -8706738460997713921]",
									"[-8706738460997713919, -8706738426637975553]",
									"[-8706738426637975551, -8706738392278237185]",
									"[-8706738392278237184, -8706738392278237184]",
									"[-8706738392278237183, -8706738357918498817]",
									"[-8706738357918498815, -8706738323558760449]",
									"[-8706738323558760447, -8706738186119806977]",
									"[-8706738186119806976, -8706738186119806976]",
									"[-8706738186119806975, -8706738151760068609]",
									"[-8706738151760068607, -8706738117400330241]",
									"[-8706738117400330240, -8706738117400330240]",
									"[-8706738117400330239, -8706738108810395649]",
									"[-8706738108810395647, -8706738100220461057]",
									"[-8706738100220461056, -8706738100220461056]",
									"[-8706738091630526463, -8706738083040591873]",
									"[-8706738083040591871, -8706738048680853505]",
									"[-8706738048680853503, -8706738014321115137]",
									"[-8706738014321115135, -8706737979961376769]",
									"[-8706737979961376768, -8706737979961376768]",
									"[-8706737979961376767, -8706737945601638401]",
									"[-8706737934864220159, -8706737932716736513]",
									"[-8706737932716736512, -8706737932716736512]",
									"[-8706737928421769216, -8706737928421769216]",
									"[-8706737911241900032, -8706737911241900032]",
									"[-8706583979614011392, -8706583979614011392]",
									"[-8705458079707168768, -8705458079707168768]",
									"[-8700954480079798272, -8700954480079798272]"
								]
							}
						}
					}
				}
			}
		},
		"rejectedPlans" : [ ]
	},
	"executionStats" : {
		"executionSuccess" : true,
		"nReturned" : 20,
		"executionTimeMillis" : 3,
		"totalKeysExamined" : 869,
		"totalDocsExamined" : 856,
		"executionStages" : {
			"stage" : "SUBPLAN",
			"nReturned" : 20,
			"executionTimeMillisEstimate" : 0,
			"works" : 890,
			"advanced" : 20,
			"needTime" : 869,
			"needYield" : 0,
			"saveState" : 0,
			"restoreState" : 0,
			"isEOF" : 1,
			"inputStage" : {
				"stage" : "PROJECTION_SIMPLE",
				"nReturned" : 20,
				"executionTimeMillisEstimate" : 0,
				"works" : 890,
				"advanced" : 20,
				"needTime" : 869,
				"needYield" : 0,
				"saveState" : 0,
				"restoreState" : 0,
				"isEOF" : 1,
				"transformBy" : {
					"name" : 1,
					"address" : 1,
					"stars" : 1,
					"_id" : 0
				},
				"inputStage" : {
					"stage" : "SORT",
					"nReturned" : 20,
					"executionTimeMillisEstimate" : 0,
					"works" : 890,
					"advanced" : 20,
					"needTime" : 869,
					"needYield" : 0,
					"saveState" : 0,
					"restoreState" : 0,
					"isEOF" : 1,
					"sortPattern" : {
						"stars" : -1
					},
					"memLimit" : 104857600,
					"limitAmount" : 20,
					"type" : "simple",
					"totalDataSizeSorted" : 664871,
					"usedDisk" : false,
					"inputStage" : {
						"stage" : "FETCH",
						"filter" : {
							"$or" : [
								{
									"loc" : {
										"$geoWithin" : {
											"$centerSphere" : [
												[
													-111.977371,
													33.600071
												],
												0.00031357300763550273
											]
										}
									}
								},
								{
									"loc" : {
										"$geoWithin" : {
											"$centerSphere" : [
												[
													-111.977341,
													33.61119
												],
												0.00031357300763550273
											]
										}
									}
								}
							]
						},
						"nReturned" : 790,
						"executionTimeMillisEstimate" : 0,
						"works" : 869,
						"advanced" : 790,
						"needTime" : 78,
						"needYield" : 0,
						"saveState" : 0,
						"restoreState" : 0,
						"isEOF" : 1,
						"docsExamined" : 856,
						"alreadyHasObj" : 0,
						"inputStage" : {
							"stage" : "IXSCAN",
							"nReturned" : 856,
							"executionTimeMillisEstimate" : 0,
							"works" : 869,
							"advanced" : 856,
							"needTime" : 12,
							"needYield" : 0,
							"saveState" : 0,
							"restoreState" : 0,
							"isEOF" : 1,
							"keyPattern" : {
								"loc" : "2dsphere"
							},
							"indexName" : "loc_2dsphere",
							"isMultiKey" : false,
							"multiKeyPaths" : {
								"loc" : [ ]
							},
							"isUnique" : false,
							"isSparse" : false,
							"isPartial" : false,
							"indexVersion" : 2,
							"direction" : "forward",
							"indexBounds" : {
								"loc" : [
									"[-8718968878589280256, -8718968878589280256]",
									"[-8706865454590722048, -8706865454590722048]",
									"[-8706795085846544384, -8706795085846544384]",
									"[-8706742309288411136, -8706742309288411136]",
									"[-8706739010753527808, -8706739010753527808]",
									"[-8706738993573658624, -8706738993573658624]",
									"[-8706738984983724031, -8706738976393789441]",
									"[-8706738976393789439, -8706738942034051073]",
									"[-8706738942034051072, -8706738942034051072]",
									"[-8706738735875620864, -8706738735875620864]",
									"[-8706738529717190656, -8706738529717190656]",
									"[-8706738529717190655, -8706738495357452289]",
									"[-8706738495357452287, -8706738460997713921]",
									"[-8706738460997713919, -8706738426637975553]",
									"[-8706738426637975551, -8706738392278237185]",
									"[-8706738392278237184, -8706738392278237184]",
									"[-8706738392278237183, -8706738357918498817]",
									"[-8706738357918498815, -8706738323558760449]",
									"[-8706738323558760447, -8706738186119806977]",
									"[-8706738186119806976, -8706738186119806976]",
									"[-8706738186119806975, -8706738151760068609]",
									"[-8706738151760068607, -8706738117400330241]",
									"[-8706738117400330240, -8706738117400330240]",
									"[-8706738117400330239, -8706738108810395649]",
									"[-8706738108810395647, -8706738100220461057]",
									"[-8706738100220461056, -8706738100220461056]",
									"[-8706738091630526463, -8706738083040591873]",
									"[-8706738083040591871, -8706738048680853505]",
									"[-8706738048680853503, -8706738014321115137]",
									"[-8706738014321115135, -8706737979961376769]",
									"[-8706737979961376768, -8706737979961376768]",
									"[-8706737979961376767, -8706737945601638401]",
									"[-8706737934864220159, -8706737932716736513]",
									"[-8706737932716736512, -8706737932716736512]",
									"[-8706737928421769216, -8706737928421769216]",
									"[-8706737911241900032, -8706737911241900032]",
									"[-8706583979614011392, -8706583979614011392]",
									"[-8705458079707168768, -8705458079707168768]",
									"[-8700954480079798272, -8700954480079798272]"
								]
							},
							"keysExamined" : 869,
							"seeks" : 13,
							"dupsTested" : 0,
							"dupsDropped" : 0
						}
					}
				}
			}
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
14. 
```sql
db.Subreview.createIndex({date: 1})

db.Subreview.aggregate([
    {$match: {date: {$gte: "2010-01-01 00:00:00"}}},
    {
        $group: {
            _id: "$user_id",
            totalUseful: {$sum: "$useful"},
            reviewCount: {$sum: 1},
            avgStars: {$avg: "$stars"}
        }
    },
    {$match: {totalUseful: {$gt: 10}}},
    {$sort: {totalUseful: -1}},
    {$limit: 10}
])
```
15. 
```sql
db.business.find(
    {categories: {$all: ["Restaurants", "Chinese"]}}
).explain("executionStats")
```

```json
{
	"queryPlanner" : {
		"plannerVersion" : 1,
		"namespace" : "yelp.business",
		"indexFilterSet" : false,
		"parsedQuery" : {
			"$and" : [
				{
					"categories" : {
						"$eq" : "Restaurants"
					}
				},
				{
					"categories" : {
						"$eq" : "Chinese"
					}
				}
			]
		},
		"winningPlan" : {
			"stage" : "COLLSCAN",
			"filter" : {
				"$and" : [
					{
						"categories" : {
							"$eq" : "Restaurants"
						}
					},
					{
						"categories" : {
							"$eq" : "Chinese"
						}
					}
				]
			},
			"direction" : "forward"
		},
		"rejectedPlans" : [ ]
	},
	"executionStats" : {
		"executionSuccess" : true,
		"nReturned" : 4428,
		"executionTimeMillis" : 139,
		"totalKeysExamined" : 0,
		"totalDocsExamined" : 192609,
		"executionStages" : {
			"stage" : "COLLSCAN",
			"filter" : {
				"$and" : [
					{
						"categories" : {
							"$eq" : "Restaurants"
						}
					},
					{
						"categories" : {
							"$eq" : "Chinese"
						}
					}
				]
			},
			"nReturned" : 4428,
			"executionTimeMillisEstimate" : 11,
			"works" : 192611,
			"advanced" : 4428,
			"needTime" : 188182,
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

```sql
db.business.createIndex({categories: 1})
```

```sql
db.business.find(
    {categories: {$all: ["Restaurants", "Chinese"]}}
).explain("executionStats")
```

```json
{
	"queryPlanner" : {
		"plannerVersion" : 1,
		"namespace" : "yelp.business",
		"indexFilterSet" : false,
		"parsedQuery" : {
			"$and" : [
				{
					"categories" : {
						"$eq" : "Restaurants"
					}
				},
				{
					"categories" : {
						"$eq" : "Chinese"
					}
				}
			]
		},
		"winningPlan" : {
			"stage" : "FETCH",
			"filter" : {
				"categories" : {
					"$eq" : "Restaurants"
				}
			},
			"inputStage" : {
				"stage" : "IXSCAN",
				"keyPattern" : {
					"categories" : 1
				},
				"indexName" : "categories_1",
				"isMultiKey" : true,
				"multiKeyPaths" : {
					"categories" : [
						"categories"
					]
				},
				"isUnique" : false,
				"isSparse" : false,
				"isPartial" : false,
				"indexVersion" : 2,
				"direction" : "forward",
				"indexBounds" : {
					"categories" : [
						"[\"Chinese\", \"Chinese\"]"
					]
				}
			}
		},
		"rejectedPlans" : [
			{
				"stage" : "FETCH",
				"filter" : {
					"categories" : {
						"$eq" : "Chinese"
					}
				},
				"inputStage" : {
					"stage" : "IXSCAN",
					"keyPattern" : {
						"categories" : 1
					},
					"indexName" : "categories_1",
					"isMultiKey" : true,
					"multiKeyPaths" : {
						"categories" : [
							"categories"
						]
					},
					"isUnique" : false,
					"isSparse" : false,
					"isPartial" : false,
					"indexVersion" : 2,
					"direction" : "forward",
					"indexBounds" : {
						"categories" : [
							"[\"Restaurants\", \"Restaurants\"]"
						]
					}
				}
			},
			{
				"stage" : "FETCH",
				"filter" : {
					"$and" : [
						{
							"categories" : {
								"$eq" : "Restaurants"
							}
						},
						{
							"categories" : {
								"$eq" : "Chinese"
							}
						}
					]
				},
				"inputStage" : {
					"stage" : "AND_SORTED",
					"inputStages" : [
						{
							"stage" : "IXSCAN",
							"keyPattern" : {
								"categories" : 1
							},
							"indexName" : "categories_1",
							"isMultiKey" : true,
							"multiKeyPaths" : {
								"categories" : [
									"categories"
								]
							},
							"isUnique" : false,
							"isSparse" : false,
							"isPartial" : false,
							"indexVersion" : 2,
							"direction" : "forward",
							"indexBounds" : {
								"categories" : [
									"[\"Restaurants\", \"Restaurants\"]"
								]
							}
						},
						{
							"stage" : "IXSCAN",
							"keyPattern" : {
								"categories" : 1
							},
							"indexName" : "categories_1",
							"isMultiKey" : true,
							"multiKeyPaths" : {
								"categories" : [
									"categories"
								]
							},
							"isUnique" : false,
							"isSparse" : false,
							"isPartial" : false,
							"indexVersion" : 2,
							"direction" : "forward",
							"indexBounds" : {
								"categories" : [
									"[\"Chinese\", \"Chinese\"]"
								]
							}
						}
					]
				}
			}
		]
	},
	"executionStats" : {
		"executionSuccess" : true,
		"nReturned" : 4428,
		"executionTimeMillis" : 9,
		"totalKeysExamined" : 4428,
		"totalDocsExamined" : 4428,
		"executionStages" : {
			"stage" : "FETCH",
			"filter" : {
				"categories" : {
					"$eq" : "Restaurants"
				}
			},
			"nReturned" : 4428,
			"executionTimeMillisEstimate" : 1,
			"works" : 4429,
			"advanced" : 4428,
			"needTime" : 0,
			"needYield" : 0,
			"saveState" : 4,
			"restoreState" : 4,
			"isEOF" : 1,
			"docsExamined" : 4428,
			"alreadyHasObj" : 0,
			"inputStage" : {
				"stage" : "IXSCAN",
				"nReturned" : 4428,
				"executionTimeMillisEstimate" : 0,
				"works" : 4429,
				"advanced" : 4428,
				"needTime" : 0,
				"needYield" : 0,
				"saveState" : 4,
				"restoreState" : 4,
				"isEOF" : 1,
				"keyPattern" : {
					"categories" : 1
				},
				"indexName" : "categories_1",
				"isMultiKey" : true,
				"multiKeyPaths" : {
					"categories" : [
						"categories"
					]
				},
				"isUnique" : false,
				"isSparse" : false,
				"isPartial" : false,
				"indexVersion" : 2,
				"direction" : "forward",
				"indexBounds" : {
					"categories" : [
						"[\"Chinese\", \"Chinese\"]"
					]
				},
				"keysExamined" : 4428,
				"seeks" : 1,
				"dupsTested" : 4428,
				"dupsDropped" : 0
			}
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
16. 
```sql
var mapFunction = function() {
    if (this.city && this.stars) {

        emit(this.city, {
            count: 1,
            sum_stars: this.stars,
            avg_stars: 0 
        });
    }
};

var reduceFunction = function(key, values) {
    var reducedValue = {
        count: 0,
        sum_stars: 0,
        avg_stars: 0
    };
    
    for (var i = 0; i < values.length; i++) {
        reducedValue.count += values[i].count;
        reducedValue.sum_stars += values[i].sum_stars;
    }
    reducedValue.avg_stars = reducedValue.count > 0 ? 
                            (reducedValue.sum_stars / reducedValue.count) : 0;

    return reducedValue;
};

db.business.mapReduce(
    mapFunction,
    reduceFunction,
    {
        out: "Map_Reduce",
        query: { 
            city: {$exists: true, $ne: null}, 
            stars: {$exists: true, $ne: null} 
        }
    }
);

db.Map_Reduce.find({}, {_id: 0, city: "$_id", value: 1}).limit(10)
```