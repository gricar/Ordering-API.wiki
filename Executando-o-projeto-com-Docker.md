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
docker build -t gricardo10/fasttechfoods-ordering-api -f .\src\Ordering.API\Dockerfile .
```

### Push (Kubernetes only)

```
docker push gricardo10/fasttechfoods-ordering-api
```


### Run
```
docker run --name fasttechfoods-ordering-api `
           --network fasttechfoods-network `
           -p 6002:8080 `
           -e "ASPNETCORE_ENVIRONMENT=Development" `
           -e "ConnectionStrings__Database=Server=ordering-mssql;Database=FastTechFoods;User Id=sa;Password=TC5HackathonFIAP;Encrypt=False;TrustServerCertificate=True" `
           -e "ConnectionStrings__RabbitMq=amqp://messagebroker:5672" `
           gricardo10/fasttechfoods-ordering-api
```