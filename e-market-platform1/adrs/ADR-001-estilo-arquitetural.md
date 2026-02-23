# ADR-001: Estilo Arquitetural

## Data
23/02/2026

## Status
Aceito

## Contexto
O E-Market Platform precisa suportar múltiplos provedores, integrações variadas (REST, CSV, batch), picos de tráfego e domínios bem delimitados: catálogo, pedidos, pagamentos, integração com fornecedores, notificações.

## Decisão
Adotar **Microservices + API Gateway + Event-Driven Architecture**

## Justificativa
- **Domínios claros**: Catálogo, Pedidos, Pagamentos, Fornecedores são contextos delimitados independentes
- **Escalabilidade independente**: Cada serviço escala conforme sua necessidade específica
- **Tecnologia adequada**: Cada serviço pode usar a melhor tecnologia para seu propósito
- **Resiliência**: Falhas isoladas não derrubam o sistema inteiro
- **Integrações variadas**: Serviço específico para integração com fornecedores permite adaptadores diferentes
- **Comunicação assíncrona**: Eventos para atualizações em tempo real sem acoplamento

## Consequências
- **Positivas**: Desacoplamento, escalabilidade, times autônomos, tecnologia adequada por contexto
- **Negativas**: Complexidade de comunicação, consistência eventual, gerenciamento de transações distribuídas
- **Mitigação**: Event-driven com Saga Pattern para consistência, API Gateway para roteamento centralizado

## Opções Rejeitadas
- **Monolítico**: Não escala para picos de tráfego, difícil manutenção com múltiplos fornecedores
- **SOA**: Muito pesado e burocrático para o contexto de e-commerce
- **Modular Monolith**: Não atende requisitos de escalabilidade independente