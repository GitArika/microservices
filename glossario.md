## Message Broker

Messageria assíncrona.

Exemplo:

Diferentes microsservicos na infraestrutura precisam se comunicar. (http/gRPC/Async)

- Http ou gRPC: Depende que ambos serviços estejam online durante a comunicação

- Async (message broker): Padrão publisher/consumer, permite microsservicos dispare/consuma eventos para comunicação.

Ou seja, a comunicação direta entre os serviços não ocorrem mais diretamente.

Principais tecnologias:
- RabbitMQ
- Kafka

### Vantagem
Caso um dos microsservicos esteja offline, a mensagem fica salva em um banco de dados e pode ser processada posteriormente

### Desvantagem
O Rastreamento e observabilidade do fluxo de aplicação também se torna distribuido, portanto complexo.


## API Gateway

Aplicação responsável por centralizar todos os endpoints de diferentes microsservicos para o frontend.

Exemplo:
Post /orders -> https://orders.domain.com/
Get /invoices -> https://invoices.domain.com/

O API Gateway redireciona as chamadas para serviços internos.
