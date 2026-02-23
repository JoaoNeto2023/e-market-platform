# E-Market Platform - OpenMarket Corp.

## Visão Geral
Plataforma de e-commerce multi-provedor que gerencia venda de produtos e serviços de múltiplos fornecedores terceirizados.

## Arquitetura

### Estilo Arquitetônico
- **Microservices** com **API Gateway**
- **Event-Driven** para comunicação assíncrona
- **Banco de Dados Poliglota** (cada serviço com BD adequado)

### Principais Serviços
1. **API Gateway**: Roteamento, autenticação, rate limiting
2. **Catalog Service**: Gestão de produtos, categorias e busca
3. **Order Service**: Processamento de pedidos e orquestração
4. **Payment Service**: Integração com gateways de pagamento
5. **Supplier Integration Service**: Sincronização com fornecedores (REST/CSV/Batch)
6. **Notification Service**: Notificações por email/SMS

### Tecnologias
- **Backend**: Node.js, Java (Spring Boot), Python (Flask)
- **Frontend**: React, React Native
- **Mensageria**: Apache Kafka
- **Bancos**: MongoDB (catálogo), PostgreSQL (pedidos), Redis (cache/pagamentos)
- **Gateway**: Kong/NGINX

## Organização do Código
- `/services` - Microserviços independentes
- `/frontend` - Aplicações cliente
- `/adrs` - Architectural Decision Records
- `/docs` - Documentação e diagramas

## Como Executar
```bash
docker-compose up -d