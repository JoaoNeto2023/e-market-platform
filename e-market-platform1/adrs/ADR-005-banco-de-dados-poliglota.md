# ADR-005: Estratégia de Banco de Dados Poliglota

## Data
23/02/2026

## Status
Aceito

## Contexto
Diferentes serviços têm requisitos de dados distintos: catálogo precisa de busca flexível e schema variável, pedidos precisam de consistência ACID, pagamentos precisam de alta performance.

## Decisão
Cada serviço gerencia seu próprio banco de dados com tecnologia apropriada:

| Serviço | Banco | Motivo |
|---------|-------|--------|
| Catalog Service | MongoDB | Documentos aninhados, busca flexível, schema variável por categoria |
| Order Service | PostgreSQL | Transações ACID, consistência forte, integridade referencial |
| Payment Service | Redis (cache) + PostgreSQL | Performance para transações + persistência confiável |
| Supplier Integration | MySQL | Relacional, integridade referencial, maturidade |
| Notification Service | MongoDB (logs) | Alto volume de escrita, sem necessidade de joins |

## Estratégia de Consistência
- Cada serviço é dono dos seus dados
- Comunicação via eventos para consistência eventual
- Saga Pattern para transações distribuídas
- CQRS para consultas que cruzam serviços

## Consequências
- **Positivas**: Performance otimizada, modelo de dados adequado por contexto
- **Negativas**: Consistência entre serviços, joins complexos, múltiplas tecnologias para operar
- **Mitigação**: API de composição no Gateway, materialized views, eventos de sincronia

## Opções Rejeitadas
- **Banco único**: Gargalo de performance, schema rígido demais para catálogo
- **Apenas NoSQL**: Inadequado para pedidos que exigem ACID
- **Apenas SQL**: Performance insuficiente para buscas no catálogo