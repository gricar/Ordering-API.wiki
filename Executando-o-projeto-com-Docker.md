## Inicializar os serviços dependentes

### Rede compartilhada

```
docker network create fasttechfoods-network
```

### Mensageria

```
docker run -d --name fasttechfoods-rabbitmq --hostname messagebroker --network fasttechfoods-network -p 5672:5672 -p 15672:15672 rabbitmq:management-alpine
```

### Banco de dados

```
docker run --name fasttechfoods-ordering-db --hostname ordering-mssql --network fasttechfoods-network -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=TC5HackathonFIAP" -p 1433:1433 -d mcr.microsoft.com/mssql/server:2022-latest
```

### Micro serviço

### Build

```
docker build -t gricardo10/fasttechfoods/ordering-api -f .\src\Ordering.API\Dockerfile .
```

### Run
```
docker run --name fasttechfoods-ordering-api -p "6002:8080" -e "ASPNETCORE_ENVIRONMENT=Development" --network fasttechfoods-network gricardo10/fasttechfoods/ordering-api
```