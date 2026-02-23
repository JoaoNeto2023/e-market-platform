# ADR-004: Comunicação Assíncrona com Eventos

## Data
23/02/2026

## Status
Aceito

## Contexto
O sistema precisa notificar mudanças de status, atualizar estoques em tempo real e processar integrações batch sem bloquear o usuário. Muitas operações não precisam de resposta imediata.

## Decisão
Adotar **Apache Kafka** como barramento de eventos para comunicação assíncrona.

## Eventos Principais
| Evento | Publisher | Consumers | Propósito |
|--------|-----------|-----------|-----------|
| `OrderCreated` | Order Service | Payment, Stock, Notification | Iniciar processo de pagamento |
| `PaymentProcessed` | Payment Service | Order, Notification | Atualizar status do pedido |
| `StockUpdated` | Catalog Service | Supplier Integration | Sincronizar com fornecedores |
| `OrderShipped` | Order Service | Notification | Notificar cliente |
| `SupplierDataChanged` | Supplier Integration | Catalog | Atualizar catálogo |
| `InventoryLow` | Catalog Service | Supplier Integration | Reabastecimento |

## Consequências
- **Positivas**: Desacoplamento, resiliência, escalabilidade, processamento em background
- **Negativas**: Consistência eventual, complexidade de debugging, ordering de eventos
- **Mitigação**: Saga Pattern para transações distribuídas, idempotência nos consumers

## Tecnologias Consideradas
- **Apache Kafka**: Escolhido pela alta vazão, persistência, ordenação por partição
- **RabbitMQ**: Rejeitado por menor capacidade de replay de eventos
- **AWS SQS**: Rejeitado por vendor lock-in