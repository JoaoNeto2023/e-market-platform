# ADR-003: Tecnologias por Serviço

## Data
23/02/2026

## Status
Aceito

## Contexto
Cada microserviço tem requisitos específicos que podem ser melhor atendidos por diferentes stacks tecnológicas. Devemos escolher a tecnologia mais adequada para cada contexto.

## Decisão
Adotar abordagem poliglota com tecnologias adequadas a cada serviço:

| Serviço | Tecnologia | Justificativa |
|---------|------------|---------------|
| API Gateway | Kong/NGINX | Performance em roteamento, rate limiting nativo |
| Catalog Service | Node.js + MongoDB | Alta performance em leitura, schema flexível para produtos |
| Order Service | Java Spring Boot | Consistência transacional, maturidade para negócios críticos |
| Payment Service | Python + Redis/PostgreSQL | Integrações com gateways, processamento rápido, bibliotecas maduras |
| Supplier Integration | Node.js | I/O intensivo, múltiplas integrações concorrentes |
| Notification Service | Node.js + Kafka | Processamento assíncrono, alta vazão |
| Frontend Web | React | Ecossistema rico, componentes reutilizáveis |
| Mobile | React Native | Compartilhamento de código com web |

## Consequências
- Times com diferentes especialidades necessárias
- Complexidade operacional (múltiplas linguagens)
- Padronização de contratos via API Gateway
- Estratégia de observabilidade unificada

## Opções Rejeitadas
- **Todas as serviços com mesma tecnologia**: Perderia benefícios de adequação ao contexto
- **Java em todos**: Overkill para serviços de I/O intensivo
- **Node.js em todos**: Inadequado para processamento transacional complexo