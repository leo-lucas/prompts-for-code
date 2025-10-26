---
title: "Hook React orientado ao domínio"
objetivo: >
  Orientar a criação de hooks reutilizáveis que encapsulam lógica de domínio, acesso a dados e integração com a interface.
quando_usar: >
  Use ao extrair regras de negócio de componentes, integrar APIs/buscadores ou compartilhar comportamentos complexos entre telas.
---

## Contexto do domínio
- Caso de uso suportado: `<narrativa ou user story>`
- Entidades/Value Objects envolvidos: `<lista de modelos de domínio>`
- Serviços colaboradores: `<contratos que o hook consome>`

## Contrato do hook
- Assinatura: `<entrada/saída esperadas>`
- Estados expostos: `<loading, data, error, flags>`
- Eventos/comandos: `<funções retornadas para o consumidor>`

## Fontes de dados
- Clientes/API utilizados: `<React Query, Apollo, REST client>`
- Estratégia de cache/sincronização: `<stale time, refetch, optimistic updates>`
- Tratamento de erros e fallback: `<padrões de retry, mensagens>`

## Integração com a UI
- Componentes consumidores: `<lista ou critérios de uso>`
- Acesso a contexto/estado global: `<providers, stores, eventos>`
- Considerações de acessibilidade: `<mensagens de status, leitura por screen reader>`

## Testes
- Estratégia: `<unitários com React Testing Library, mocks de rede>`
- Cenários mínimos: `<sucesso, falha, estados intermediários>`
- Ferramentas auxiliares: `<msw, vi.mock, factories>`

## Formato da resposta
1. Resumo da arquitetura do hook e dependências.
2. Implementação completa (TypeScript preferencialmente) com comentários pontuais.
3. Exemplos de uso e casos de teste automatizados.
4. Checklist de observabilidade (logs, métricas, tracing se aplicável).

## Observações adicionais
- Critérios de aceitação: `<condições verificáveis>`
- Migrações/feature toggles: `<passos para rollout seguro>`
- Próximos passos sugeridos: `<ideias de evolução>`
