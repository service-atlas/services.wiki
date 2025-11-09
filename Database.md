This api uses Neo4j as its database. This database was chosen because it seemed like a good fix for the relational nature of the objects and I didn't know it, so it was a good excuse to try it out. Currently the application gets the connection info for the database from environment variables.

## Node Types and dependencies
Four node types exist in this schema.
- Service
- Debt
- Release
- Team

Services can have the following relationships:
- A service can depend on another service
- A service can depend on a _specific version_ of another service
- A service releases a release
- A service owns a debt
- A team owns a service

See below for all relationships a sample service can have


```mermaid
flowchart LR
    id1((Service A)) -- Depends On --> id2((Service B))
    id3((Service C)) -- Depends On v1.2.5 --> id1
    id1 -- Released --> r1([Release 1])
    id1 -- Released --> r2([Release 2])
    id2 -- Released --> r3([Release 3])
    id1 -- Owns --> d1([Debt 1])
    id2 -- Owns --> d2([Dept 2])
    t1([Team A]) -- Owns --> id1
    t2([Team B]) -- Owns --> id2
    t1 -- Owns --> id3
```


