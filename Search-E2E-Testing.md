## Indexes

The index is specified by using the index field in a query

Limitation: Limited to indexes under same owner.

## Partitions

The partition is specified using the composite field in a query. An Index needs to be set-up before search can be used.

@todo: Setting up an index

## Query

### Conditions

I can certainly provide documentation for the conditions used within your search query structure.

Your system uses a Boolean structure (Bool) containing an array of Cases (All, One, None), where each Case holds one or more Conditions (Term, Filter, Match, Range, GeoDistance).

Here is the documentation for the core condition types and the logic that encapsulates them:

Query Condition Documentation

Your search system evaluates documents against a set of rules defined in the Bool structure. A document matches the query if the top-level Bool evaluates to true.

1. Boolean Structure (Bool)

The Bool object is the container for all logic. It allows you to combine multiple conditions using standard boolean operators.
Field	Type	Description
All	[]Case	All conditions in this array must be true for the Bool to be true (AND logic).
One	[]Case	At least one condition in this array must be true for the Bool to be true (OR logic).
None	[]Case	All conditions in this array must be false for the Bool to be true (NOR logic).
Not	*Bool	Negates the result of the contained Bool object (NOT logic).

2. Condition Types (Case)

The Case object is an interface that allows defining a specific rule using a Field and an Operator (Op). It must contain exactly one of the following condition types:
Condition Type	Description
Term	A simple field-value comparison using string equality or set membership.
Filter	A comparison using various operators like >, <, !=, or set inclusion/exclusion.
Match	A full-text comparison using string searching (e.g., prefix, contains).
Range	Checks if a numeric or date field falls within specified bounds.
GeoDistance	Checks if a document's geographic coordinates are within a specified distance of a reference point.

### Operations

### Match

### Filter

### Term

### Range

You can use a range query on a numerical value or date to filter results.

```json
{
  "query": {
  "index": "classified-ad-location-category",
	"composite": {
		"location": "detroit",
		"category": "Vehicle"
	},
    "bool": {
      "all": [
        {
          "range": {
            "field": "price",
            "from": "0",
            "to": "50000.00"
          }
        },
	        {
          "range": {
            "field": "datePosted",
            "from": "2025-09-01",
            "to": "2025-10-31"
          }
        }
      ]
    },
    "source": ["id", "title", "price", "datePosted"],
    "sort": [
      { "field": "price", "order": "asc" },
      { "field": "postDate", "order": "asc" }
    ],
    "limit": 10,
    "offset": 0
  }
}
```

### Geo Distance

Supports geo spacial search in the form of a document with a nested object containing lat lon or a field that is a string with a comma separating lat,lon.

```json
{
  "query": {
  "index": "classified-ad-location-category",
	"composite": {
		"location": "detroit",
		"category": "vehicle"
	},
    "limit": 10,
    "offset": 0,
    "bool": {
      "all": [
        {
          "geoDistance": {
            "field": "coordinates",
            "lat": 42.3314,
            "lon": -83.0458,
            "distance": 1,
            "unit": "km"
          }
        }
      ]
    }
  }
}
```

Example Response:
```json
[
  {
    "category": "vehicle",
    "coordinates": {
      "lat": 42.3314,
      "lon": -83.0458
    },
    "datePosted": "2024-09-01T10:00:00Z",
    "description": "Excellent condition, always garaged. Must see!",
    "id": "c43f3b74-a0d9-11f0-b8b5-befd7c762a0a",
    "isPromoted": true,
    "location": "detroit",
    "price": 35000,
    "rating": 4.8,
    "seller": {
      "isVerified": true,
      "joinDate": "2022-01-15T00:00:00Z"
    },
    "status": "active",
    "title": "2020 Ford Mustang GT - Low Miles",
    "userId": "44e8b438-a061-70ca-faa7-3d3e93c015cb",
    "views": 1200
  }
]
```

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

### Range Buckets

You can define your buckets using ranges and have the data distributed between each bucket depending on which range it falls into.

```json
{
  "query": {
  "index": "classified-ad-location-category",
	"composite": {
		"location": "detroit",
		"category": "Vehicle"
	},
    "aggs": {
      "name": "ProductAnalyticsByCategory",
      "groupBy": ["category"],
      "metrics": [
        {
          "type": "sum",
          "fields": { "price": "totalSales" }
        },
        {
          "type": "avg",
          "fields": { "price": "averagePrice" }
        },
        {
          "type": "median",
          "fields": { "price": "priceMedian" }
        },
        {
          "type": "percentile",
          "percentile": 90.0,
          "fields": { "price": "priceP90" }
        },
        {
          "type": "std_dev",
          "fields": { "price": "priceStdDev" }
        }
      ],
      "aggs": {
        "name": "PriceDistribution",
        "rangeBuckets": {
          "price": [
            { "key": "lowCost", "from": 0.0, "to": 50.0 },
            { "key": "midRange", "from": 50.0, "to": 200.0 },
            { "key": "highEnd", "from": 200.0, "to": 10000.0 }
          ]
        },
        "metrics": [
          {
            "type": "count",
            "fields": { "id": "itemCount" }
          }
        ]
      }
    }
  }
}
```

example response:
```json
{
  "name": "ProductAnalyticsByCategory",
  "buckets": [
    {
      "key": "Vehicle",
      "count": 3,
      "metrics": {
        "averagePrice": 16933.333333333332,
        "priceMedian": 9500,
        "priceP90": 32700,
        "priceStdDev": 18975.334867488724,
        "totalSales": 50800
      },
      "buckets": [
        {
          "key": "lowCost",
          "count": 0,
          "metrics": {
            "itemCount": 0
          }
        },
        {
          "key": "midRange",
          "count": 0,
          "metrics": {
            "itemCount": 0
          }
        },
        {
          "key": "highEnd",
          "count": 2,
          "metrics": {
            "itemCount": 0
          }
        }
      ]
    }
  ]
}
```

### Date Histogram

Supports building a date histogram.

```json
{
  "query": {
  "index": "classified-ad-location-category",
	"composite": {
		"location": "detroit",
		"category": "Vehicle"
	},
    "aggs": {
      "name": "monthly_activity",
      "dateHistogram": {
        "field": "datePosted",
        "interval": "month"
      },
      "metrics": [
        {
          "type": "avg",
          "fields": {
            "price": "average_monthly_price"
          }
        }
      ]
    }
  }
}
```

example response:
```json
{
  "name": "monthly_activity",
  "buckets": [
    {
      "key": "2025-09",
      "count": 2,
      "metrics": {
        "average_monthly_price": 24000
      }
    },
    {
      "key": "2025-10",
      "count": 1,
      "metrics": {
        "average_monthly_price": 2800
      }
    }
  ]
}
```

### Cardinality

Provides cardinality metric along with a host of other metrics like mean, median, mode, max, sum, standard deviation, etc.

Note: group by is not required using top level grouping.

```json
{
  "query": {
  "index": "classified-ad-location-category",
	"composite": {
		"location": "detroit",
		"category": "Vehicle"
	},
    "bool": {
      "all": []
    },
    "aggs": {
      "name": "global_metrics",
      "metrics": [
        {
          "type": "cardinality",
          "fields": {
            "status": "distinct_statuses"
          }
        },
        {
          "type": "cardinality",
          "fields": {
            "location": "distinct_locations"
          }
        },
        {
          "type": "sum",
          "fields": {
            "views": "total_views"
          }
        }
      ]
    }
  }
}
```

example response:
```json
{
  "name": "global_metrics",
  "buckets": [
    {
      "key": "",
      "count": 3,
      "metrics": {
        "distinct_locations": 1,
        "distinct_statuses": 2,
        "total_views": 8800
      }
    }
  ]
}
```

### TopHits

Bucket the top hits of the aggregation.

```json
{
  "query": {
  "index": "classified-ad-location-category",
	"composite": {
		"location": "detroit",
		"category": "Vehicle"
	},
    "bool": {
      "all": []
    },
    "aggs": {
      "name": "ads_by_status",
      "groupBy": ["status"],
      "metrics": [
        {
          "type": "count",
          "fields": {
            "title": "ad_count"
          }
        }
      ],
      "topHits": {
        "size": 2,
        "sort": [
          {
            "field": "views",
            "order": "desc"
          },
          {
            "field": "price",
            "order": "asc"
          }
        ],
        "source": ["title", "price", "views"]
      }
    }
  }
}
```

response example:
```json
{
  "name": "ads_by_status",
  "buckets": [
    {
      "key": "active",
      "count": 2,
      "metrics": {
        "ad_count": 0
      },
      "topHits": [
        {
          "price": 38500,
          "title": "2024 Ford Bronco Sport",
          "views": 4500
        },
        {
          "price": 2800,
          "title": "1998 Ford F-150 Pickup",
          "views": 1200
        }
      ]
    },
    {
      "key": "pending",
      "count": 1,
      "metrics": {
        "ad_count": 0
      },
      "topHits": [
        {
          "price": 9500,
          "title": "2015 Chevy Malibu LT",
          "views": 3100
        }
      ]
    }
  ]
}
```