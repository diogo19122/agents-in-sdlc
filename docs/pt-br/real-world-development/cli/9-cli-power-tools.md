---
title: "Lição 9 - Comandos de barra no GitHub Copilot CLI"
description: "Explore comandos de barra para gerenciar contexto, selecionar modelos, compartilhar sessões e delegar trabalho opcionalmente."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

O GitHub Copilot CLI inclui vários comandos de barra para acessar recursos avançados e opções de configuração.

## Gerenciar o contexto

Use `/context` para visualizar o modelo, o uso de tokens e a divisão do contexto. Use `/compact` para compactar a conversa.

Use `/clear` ou `/new` ao mudar para uma tarefa não relacionada e começar uma conversa nova.

## Selecionar o modelo

Digite `/model` para listar os modelos disponíveis e escolher o que melhor se adapta à tarefa.

## Compartilhar uma sessão

O comando `/share` pode exportar uma sessão como Markdown ou HTML, criar um link compartilhável ou publicar um gist no GitHub.

Antes de compartilhar, revise o conteúdo exportado. Ele pode incluir prompts, respostas e detalhes do projeto.

## Escalar ou delegar

O Copilot CLI oferece recursos opcionais para tarefas maiores:

- `/fleet` divide subtarefas independentes entre subagentes;
- `/worktree` cria uma worktree isolada;
- `/delegate` envia uma tarefa ao agente de nuvem do Copilot.

Esses comandos podem criar trabalho local ou remoto adicional. Use uma tarefa bem delimitada e revise o resultado pelo fluxo normal.

## Resumo e próximos passos

Os comandos de barra permitem configurar o Copilot, compartilhar sessões e inspecionar o estado da conversa. Continue para a [revisão final][next-lesson].

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
