---
title: "Lição 10 - Resumo e próximos passos"
description: "Recapitule o fluxo do Copilot CLI, dois pull requests, personalizações reutilizáveis e recursos adicionais."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Você usou o GitHub Copilot CLI em um fluxo contínuo da Tailspin Toys. Nesta jornada, você:

- preparou um Codespace e o Copilot CLI;
- adicionou avaliações por estrelas e criou o primeiro pull request;
- usou os modos Plan, Autopilot e Interactive;
- aplicou instruções personalizadas e a skill `quality-checks`;
- configurou o Playwright MCP;
- criou um agente de QA;
- revisou a implementação e autorizou o Agent Merge;
- explorou comandos de barra.

## O que você entregou

O workshop tem dois marcos de PR:

1. **Avaliações por estrelas**: exibem `starRating` e um estado explícito para jogos sem avaliação.
2. **Filtragem e qualidade**: implementa filtros, atualiza instruções e a skill, cria um perfil de QA e inclui testes.

## Verificação

Use testes automatizados, inspeção no navegador e evidências do agente. A skill `quality-checks` executa testes unitários, lint e verificação de tipos. O agente de QA reúne esses resultados com uma revisão de requisitos e cobertura.

## Boas práticas

O contexto e as ferramentas moldam o trabalho do agente. Reutilize instruções, skills e agentes personalizados e ajuste-os às necessidades da equipe.

Use **Plan** para definir uma abordagem, **Interactive** para revisar mudanças e **Autopilot** para tarefas bem delimitadas.

## Próximos passos

Continue usando o Copilot em código de produção, projetos pessoais e protótipos. Compartilhe o que aprendeu com a equipe e consulte a documentação.

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
