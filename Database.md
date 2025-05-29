This api uses Neo4j as its database. This database was chosen because it seemed like a good fix for the relational nature of the objects and I didn't know it, so it was a good excuse to try it out. Currently the application gets the connection info for the database from environment variables.

## Node Types and dependencies
Three node types exist in this schema.
- Service
- Debt
- Release

Services can have the following relationships:
- A service can depend on another service
- A service can depend on a _specific version_ of another service
- A service releases a release
- A service owns a debt

See below for all relationships a sample service can have

![visualisation](https://github.com/user-attachments/assets/5342901f-4976-4ffa-9d01-2d63ec751368)


