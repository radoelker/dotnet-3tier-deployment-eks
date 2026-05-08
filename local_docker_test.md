# Commands used to verify it works locally:
```
docker volume create postgres_data

docker network create cats_net

docker container run -d --name db -e POSTGRES_USER=postgres -e POSTGRES_PASSWORD=admin123 -v postgres_data:/var/lib/postgresql -p 5432:5432 --network cats_net postgres:18.3-alpine3.23

docker run -d --name my-api --network cats_net -p 5000:80 -e ConnectionStrings__Basic3Tier="Host=db;Port=5432;Database=basic3tier;Username=postgres;Password=admin123" radoelker/basic3tier-api:latest

docker run -p 8085:80 radoelker/basic3tier-ui:latest
```
