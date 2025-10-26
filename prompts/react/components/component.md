---
title: "Componente React alinhado ao domínio"
objetivo: >
  Guiar a implementação ou refatoração de componentes React que respeitam limites de domínio e padrões de design do produto.
quando_usar: >
  Use ao criar componentes novos, extrair widgets de páginas existentes ou adaptar elementos para refletir regras de negócio específicas.
---

## Contexto do domínio
- Bounded context: `<nome do contexto ou módulo>`
- Papel do componente: `<descrição da responsabilidade no domínio>`
- Dependências externas: `<hooks, serviços, libs de UI>`

## Requisitos funcionais
- Fluxos principais: `<narrativas de uso, estados esperados>`
- Integração com serviços de domínio: `<métodos/contratos a invocar>`
- Regras de negócio relevantes: `<restrições, cálculos, validações>`

## Requisitos de UX/UI
- Referência visual: `<link para mockup ou especificação>`
- Tokens/design system: `<cores, espaçamentos, tipografia, componentes base>`
- Acessibilidade: `<regras de navegação, aria-attributes, estados de foco>`

## Estado e dados
- Fonte de dados: `<store, query hook, props>`
- Estratégia de sincronização: `<cache, otimizações, suspense>`
- Erros e carregamento: `<comportamentos visuais e mensagens>`

## Testes e métricas
- Testes obrigatórios: `<Testing Library, Playwright, etc.>`
- Cenários críticos: `<renderização, interações, regressões>`
- Métricas/telemetria: `<eventos de analytics, logs>`

## Formato da resposta desejada
1. Resumo arquitetural destacando dependências de domínio.
2. Código do componente organizado por arquivos (JS/TSX, estilos, stories se aplicável).
3. Casos de teste automatizados e orientações de execução.
4. Checklist de acessibilidade e passos manuais sugeridos.

## Observações adicionais
- Critérios de aceitação: `<lista verificável>`
- Guia de integração: `<como expor o componente, rotas ou providers necessários>`
- Follow-ups: `<débitos técnicos, experimentos futuros>`
