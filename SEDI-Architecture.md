<img width="93" alt="Screen Shot 2022-11-21 at 4 21 36 PM" src="https://user-images.githubusercontent.com/73197190/203161183-95140a1c-69fa-4fb2-93c6-18c131fe8cea.png">
SEDI

Clean energy data store global distribution.

```mermaid
flowchart BT
proxy-->sanfran[San Francisco]
proxy-->montreal[Montreal]
proxy-->london[London]
proxy-->dublin[Dublin]
proxy-->ashburn[Ashburn VA]
proxy-->frankfurt[Frankfurt]
proxy-->stockholm[Stockholm]
proxy-->paris[Paris]
proxy-->copenhagen[Copenhagen]
proxy-->auckland[Auckland]
proxy-->oslo[Oslo]
subgraph AWS EDGE
proxy
end
subgraph AWS Data Centers
sanfran
montreal
london
dublin
ashburn
frankfurt
stockholm
paris
end
subgraph Azure Data Centers
copenhagen
auckland
oslo
end
```