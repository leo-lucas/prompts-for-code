# Catálogo de prompts React + DDD

Esta pasta concentra templates pensados para equipes React que organizam o código a partir de bounded contexts e serviços de domínio. Cada arquivo apresenta um cabeçalho com metadados e seções guiadas para capturar os detalhes importantes antes de acionar um assistente de IA.

## Estrutura
- `react/components/`: guias para componentes de interface conectados ao domínio.
- `react/hooks/`: prompts que descrevem hooks responsáveis por expor regras de negócio e integrações.
- `react/services/`: modelos para serviços/classes que encapsulam lógica de domínio consumida pela UI.

## Boas práticas
- Descreva claramente o contexto de domínio, incluindo entidades, agregados e invariantes críticos.
- Informe dependências técnicas (bibliotecas, clients de dados, ferramentas de estado) e formato esperado da resposta.
- Liste critérios de aceitação e estratégias de testes automatizados para garantir qualidade.
- Registre observações pós-entrega (métricas, rollout, follow-ups) para evoluir o prompt ao longo do tempo.
