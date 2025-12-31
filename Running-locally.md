## Prerequisites
- docker
- [Bruno](https://www.usebruno.com/) (optional)

## Backend Only
To setup a backend only on your local environment you will need to do the following

1. Create a new folder to store the compose and `.env` files in
2. Create a `.env` file that contains the following: 
- `DB_URL`: typically `neo4j://neo4j`
- `DB_USERNAME`: a username for your local neo4j instance
- `DB_PASSWORD`: a password for your local neo4j instance
3. Copy the following yaml into a new `compose.yml` file

```yaml
services:
  neo4j:
    image: neo4j
    ports:
      - "7474:7474"
      - "7687:7687"
    env_file:
      - .env
    environment:
      NEO4J_AUTH: ${DB_USERNAME}/${DB_PASSWORD}
    healthcheck:
      test: [ "CMD-SHELL", "wget --no-verbose --tries=1 --spider localhost:7474 || exit 1" ]
      interval: 5s
      timeout: 3s
      retries: 5

  backend:
    image: ghcr.io/service-atlas/backend:latest
    ports:
      - "8080:8080"
    depends_on:
      neo4j:
        condition: service_healthy
    env_file:
      - .env

networks:
  default:
    name: service-atlas
```

4. Run `docker compose up` to start the service

## To Add Demo Data
1. Complete the steps above
2. Download the service atlas backend repository
3. Open the `HTTP_COLLECTION` folder with Bruno
4. Run the `Sample Service Map` folder in the collection

## Full Demo
If you wish to run a full demo, use the following docker compose file instead:
```yaml
services:
  neo4j:
    image: neo4j
    ports:
      - "7474:7474"
      - "7687:7687"
    env_file:
      - .env
    environment:
      NEO4J_AUTH: ${DB_USERNAME}/${DB_PASSWORD}
    healthcheck:
      test: [ "CMD-SHELL", "wget --no-verbose --tries=1 --spider localhost:7474 || exit 1" ]
      interval: 5s
      timeout: 3s
      retries: 5

  backend:
    image: ghcr.io/service-atlas/backend:latest
    ports:
      - "8080:8080"
    depends_on:
      neo4j:
        condition: service_healthy
    env_file:
      - .env

  frontend:
    image: ghcr.io/service-atlas/frontend:latest
    ports:
      - "3000:3000"
    depends_on:
      - backend
    environment:
      # Point the Nuxt app to the backend running in this compose
      # Use localhost so the browser (running on the host) can reach it via the published port
      NUXT_PUBLIC_API_URL: http://localhost:8080
      API_URL: http://localhost:8080

networks:
  default:
    name: service-atlas
```