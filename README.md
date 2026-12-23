# banking-validation
 
> **Aviso:** este código **não é de minha autoria**. Ele faz parte de um curso da Alura sobre observabilidade e métricas (Back-ends Modernos em Java: Reatividade, Observabilidade e Performance, instrutor: João Victor). Mantenho aqui apenas para estudo e consulta.
 
## O que faz
 
API reativa que guarda a situação cadastral das agências. É consultada pelo [banking-service](https://github.com/pedrobuzolin/banking-service-observabilidade) e, quando uma agência passa a `INATIVO`, publica uma mensagem no Kafka.
 
## Tecnologias
 
Java 21, Quarkus 3.15.1, Mutiny, Hibernate Reactive com Panache, PostgreSQL e Kafka com Avro e Schema Registry.
 
## Onde consultar cada assunto
 
| Assunto | Arquivo (dentro de `src/main/java/br/com/alura`, quando for Java) |
|---|---|
| Endpoints reativos | `controller/SituacaoCadastralController.java` |
| Transação e envio de eventos | `service/SituacaoCadastralService.java` |
| Kafka com `MutinyEmitter` e com o cliente Vert.x | `messaging/InativarAgenciaProducer.java` |
| Configuração manual do producer | `messaging/configuration/KafkaConfiguration.java` |
| Schema Avro | `src/main/avro/Agencia.avsc` |
| Ambiente local | `docker-compose.yml` |
 
## Endpoints (porta 8181)
 
| Método | Caminho |
|---|---|
| GET, POST, PUT | `/situacao-cadastral` |
| GET | `/situacao-cadastral/{cnpj}` |
 
## Como rodar
 
Precisa de JDK 21 e Docker.
 
```bash
docker compose up -d
./mvnw quarkus:dev
```
