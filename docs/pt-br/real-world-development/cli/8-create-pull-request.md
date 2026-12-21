---
title: "Exercício 8 - Criar um pull request"
description: "Use o Copilot CLI para preparar, revisar e criar um pull request."
authors:
  - geektrainer
lastUpdated: 2026-10-12
---

Neste exercício, você reunirá a implementação, as instruções, os testes, o perfil de QA e as evidências de verificação em um pull request para revisão.

## Preparar a revisão

1. Confirme que você está na branch `game-filters-cli` e que a implementação está completa.
2. Execute o `/diff` e revise os arquivos de dados, interface e testes.
3. Execute o conjunto de verificações do projeto e resolva qualquer falha.
4. Confirme que o relatório de QA distingue aprovados, falhas e itens bloqueados.

## Criar o pull request

Use o Copilot CLI para localizar a issue de filtragem e criar o pull request da branch atual:

```plaintext
Find the issue in this repository related to filtering games by category and publisher. Create a pull request from the current branch and associate it with the correct issue.
```

Revise o título e a descrição do PR. Confirme que ele explica a filtragem, as instruções atualizadas, a skill de verificações, o agente de QA e os testes.

## Revisar e mesclar

Antes do merge:

- revise o diff completo;
- confirme que os fluxos de CI passam;
- confirme que a filtragem foi testada no navegador;
- confirme que o relatório de QA contém evidências;
- resolva comentários e solicitações de alteração.

Use o Agent Merge somente depois de concluir a revisão e das verificações exigidas.
