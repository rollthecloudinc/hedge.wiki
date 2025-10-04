## Indexes

The index is specified by using the index field in a query

Limitation: Limited to indexes under same owner.

## Partitions

The partition is specified using the composite field in a query. An Index needs to be set-up before search can be used.

@todo: Setting up an index

## Union Query

A union query combines results across multiple partitions into a single result set.

The below query is a simple example that merely combines the same query 3 times. So 3 duplicate records are present in the result set.

Query:
```json
{ "union":
{"queries": [
{
  "index": "8c11a17b-94be-11f0-a161-1ea64a6f54e7",
	"composite": {
		"senderId": "cfcd0b3f-b18a-4d36-928f-108264b45986",
		"recipientId": "d44be993-bbeb-453f-996b-a0ca72768679"
	},
  "bool": {
    "one": [
      {
        "bool": {
          "all": [
            {
              "term": {
                "field": "id",
                "value": "52214085-9531-11f0-8542-fe0add70a39d",
                "modifiers": {
                  "operation": 0
                }
              }
            }
          ]
        }
      }
    ]
  }
},
{
  "index": "8c11a17b-94be-11f0-a161-1ea64a6f54e7",
	"composite": {
		"senderId": "cfcd0b3f-b18a-4d36-928f-108264b45986",
		"recipientId": "d44be993-bbeb-453f-996b-a0ca72768679"
	},
  "bool": {
    "one": [
      {
        "bool": {
          "all": [
            {
              "term": {
                "field": "id",
                "value": "52214085-9531-11f0-8542-fe0add70a39d",
                "modifiers": {
                  "operation": 0
                }
              }
            }
          ]
        }
      }
    ]
  }
},
{
  "index": "8c11a17b-94be-11f0-a161-1ea64a6f54e7",
	"composite": {
		"senderId": "cfcd0b3f-b18a-4d36-928f-108264b45986",
		"recipientId": "d44be993-bbeb-453f-996b-a0ca72768679"
	},
  "bool": {
    "one": [
      {
        "bool": {
          "all": [
            {
              "term": {
                "field": "id",
                "value": "52214085-9531-11f0-8542-fe0add70a39d",
                "modifiers": {
                  "operation": 0
                }
              }
            }
          ]
        }
      }
    ]
  }
}
	]
}
}
```

## Subquery

A subquery can be used with a IN or NOT IN operation. You specify the result fieldto use to match against the parent field.

```json
{"query":
{
  "index": "8c11a17b-94be-11f0-a161-1ea64a6f54e7",
	"composite": {
		"senderId": "cfcd0b3f-b18a-4d36-928f-108264b45986",
		"recipientId": "d44be993-bbeb-453f-996b-a0ca72768679"
	},
  "bool": {
    "one": [
      {
        "bool": {
          "all": [
            {
              "term": {
                "field": "id",
								"modifiers": {
									"operation": 9
								},
                "subquery": {
									"resultField": "id",
									"index": "8c11a17b-94be-11f0-a161-1ea64a6f54e7",
									"composite": {
										"senderId": "cfcd0b3f-b18a-4d36-928f-108264b45986",
										"recipientId": "d44be993-bbeb-453f-996b-a0ca72768679"
									},
									"bool": {
										"one": [
											{
												"bool": {
													"all": [
														{
															"term": {
																"field": "id",
  															"value": "52214085-9531-11f0-8542-fe0add70a39d",
																"modifiers": {
																	"operation": 0
																}
															}
														}
													]
												}
											}
										]
									}								
								}
              }
            }
          ]
        }
      }
    ]
  }
}
}
```

## Aggregations

You can use an optional group by field(s) with metrics to calculate per group and get buckets back with the aggregated statistical data.

```json
{"query":
{
  "index": "classified-ad-location-category",
	"composite": {
		"location": "detroit",
		"category": "Vehicle"
	},
"aggs": {
      "name": "status_breakdown",
      "groupBy": ["status"], 
      "metrics": [
        {
          "type": "avg",
          "fields": {
            "price": "averagePriceByStatus" 
          }
        }
      ],
      "aggs": { 
        "name": "promotion_breakdown",
        "groupBy": ["isPromoted"],
        "metrics": [
          {
            "type": "sum",
            "fields": {
              "views": "totalViewsForPromotionType" 
            }
          },
          {
            "type": "max",
            "fields": {
              "price": "highestPricedItem"
            }
          }
        ]
      }}
}
}
```

Example Response
```json
{
  "name": "status_breakdown",
  "buckets": [
    {
      "key": "active",
      "count": 2,
      "metrics": {
        "averagePriceByStatus": 20650
      },
      "buckets": [
        {
          "key": "true",
          "count": 1,
          "metrics": {
            "highestPricedItem": 38500,
            "totalViewsForPromotionType": 4500
          }
        },
        {
          "key": "false",
          "count": 1,
          "metrics": {
            "highestPricedItem": 2800,
            "totalViewsForPromotionType": 1200
          }
        }
      ]
    },
    {
      "key": "pending",
      "count": 1,
      "metrics": {
        "averagePriceByStatus": 9500
      },
      "buckets": [
        {
          "key": "false",
          "count": 1,
          "metrics": {
            "highestPricedItem": 9500,
            "totalViewsForPromotionType": 3100
          }
        }
      ]
    }
  ]
}
```