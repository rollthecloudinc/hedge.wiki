This document will describe the architectural strategy for introducing carbon awareness into Vertigo. 

## Renewable Redirect (RR)

Redirect edge requests to data centers favoring renewable energy and/or lower carbon intensity. World wide future carbon intensity estimations from the Carbon Aware API will be aggregated periodically by renewable reservoir lambda to shared object store. The reservoir data will also be available to browsers directly through cloudfront. Modern JavaScript applications can access this data and determine for themselves the best data center bypassing the edge redirect.

```mermaid
flowchart LR
subgraph client
browser
end
subgraph AWS
subgraph edge location
browser-->renewable_redirect
renewable_redirect-->objectstore
cloudfront-->objectstore
browser-->cloudfront
end
subgraph us-east-2
renewable_redirect-->api1
renewable_reservoir-->objectstore
end
subgraph us-west-1
renewable_redirect-->api2
end
subgraph eu-west-2
renewable_redirect-->api3
end
subgraph eu-west-1
renewable_redirect-->api4
end
end
```

## Favored Determination Strategy

Document strategy to make best determination for redirect of requests to data centers running on the best combination of renewables and/or low carbon intensity.