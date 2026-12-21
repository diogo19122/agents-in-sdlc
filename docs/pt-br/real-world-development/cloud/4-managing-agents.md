---
title: "Exercício 4 - Monitorar e gerenciar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Use a [página de agentes][agents-page] do GitHub como central de monitoramento para acompanhar as tarefas atribuídas ao agente de nuvem.

Neste exercício, você:

- monitorará tarefas de agentes;
- revisará sessões em andamento;
- orientará uma sessão ativa.

## Monitorar tarefas

1. Abra a [página de agentes do Copilot](https://github.com/copilot/agents).
2. Selecione uma tarefa ativa.
3. Revise as etapas realizadas pelo Copilot.
4. Use o painel de pull request à direita para monitorar os arquivos alterados.

## Orientar uma sessão ativa

Enquanto o modo de alto contraste estiver sendo implementado, solicite ao agente que adicione também um modo claro:

```plaintext
While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
```

Use o diálogo **Steer active session while Copilot is working** para enviar o prompt.

[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview

O Copilot reconhecerá o prompt e incluirá o novo requisito na sessão ativa.

## Resumo e próximos passos

Você monitorou tarefas, revisou o painel de pull request e orientou uma sessão em execução. Em seguida, [itere sobre os pull requests][next-lesson].

[next-lesson]: ../5-iterating/
