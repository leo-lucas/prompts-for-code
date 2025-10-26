# Prompts para projetos React orientados a domínio

Este repositório concentra modelos de prompts para guiar assistentes de IA na geração de código React seguindo princípios de Domain-Driven Design (DDD). Cada template destaca o contexto de domínio, integrações e expectativas de testes para garantir entregas alinhadas ao produto.

## Objetivos
- Facilitar a criação de prompts consistentes para componentes, hooks e serviços usados em aplicações React.
- Preservar regras de negócio ao separar responsabilidades entre camadas de domínio e apresentação.
- Servir como ponto de partida para personalização conforme equipes e bounded contexts.

## Estrutura do repositório
```
prompts/
  react/
    components/   # Templates para componentes de interface conectados ao domínio
    hooks/        # Modelos de hooks reutilizáveis que expõem regras de negócio
    services/     # Guias para serviços/classes de domínio consumidos pela UI
```

Cada arquivo contém seções sugeridas, exemplos de detalhes relevantes e variáveis que você pode preencher antes de enviar o prompt ao assistente.

## Como usar
1. Escolha a categoria que melhor representa a tarefa (componente, hook ou serviço de domínio).
2. Copie o template correspondente e preencha os campos marcados com `<...>`.
3. Descreva com clareza contexto do domínio, dependências, critérios de aceitação e requisitos de testes.
4. Compartilhe o prompt com o modelo de IA e revise a resposta, registrando aprendizados para futuras iterações.

## Contribuindo
1. Crie um fork do repositório e trabalhe em uma branch dedicada.
2. Siga o formato existente e mantenha o foco em cenários React + DDD ao propor novos templates.
3. Abra um Pull Request descrevendo como o prompt deve ser aplicado e quais desafios de domínio ele resolve.

Sugestões de melhorias são bem-vindas! Ajude a expandir o catálogo com exemplos reais de projetos React orientados a domínio.
