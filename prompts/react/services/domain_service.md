---
title: "Serviço de domínio front-end"
objetivo: >
  Definir um serviço/classe que aplica regras de negócio do domínio e orquestra integrações para consumo por componentes React.
quando_usar: >
  Use ao encapsular lógica complexa, coordenar múltiplas fontes de dados ou preparar dados para apresentação seguindo DDD.
---

## Contexto do domínio
- Bounded context: `<nome do domínio>`
- Problema a resolver: `<descrição do fluxo ou caso de uso>`
- Entidades e agregados relacionados: `<lista>`

## Contrato do serviço
- Interface pública: `<métodos expostos, assinatura, retornos>`
- Dependências: `<repositórios, clients, adapters>`
- Garantias: `<invariantes, validações, políticas de consistência>`

## Regras de negócio
- Fluxos decisórios: `<condições, branching>`
- Tratamento de erros: `<tipos de exceção, mensagens>`
- Eventos/domínios correlatos: `<eventos disparados, logs necessários>`

## Integração com a camada de apresentação
- Hooks/componentes consumidores: `<pontos de integração>`
- Mapeamento DTO -> ViewModel: `<transformações necessárias>`
- Considerações de performance: `<memoização, batching, lazy loading>`

## Testes e validação
- Estratégia de testes: `<unitários com mocks, testes de contrato>`
- Casos críticos: `<regras que não podem quebrar>`
- Métricas/monitoramento: `<instrumentação desejada>`

## Formato da resposta
1. Diagrama textual ou descrição da arquitetura (Context > Service > Adapters).
2. Código da interface e implementação (TypeScript) com dependências explícitas.
3. Exemplos de uso pelos hooks/componentes e suíte de testes.
4. Recomendações de rollout e migração se substituir lógica existente.

## Observações adicionais
- Critérios de aceitação: `<lista verificável>`
- Debitos técnicos conhecidos: `<ajustes pendentes>`
- Referências: `<links para documentação do domínio>`
