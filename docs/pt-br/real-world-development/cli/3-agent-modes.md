---
title: "Lição 3 - Modos de agente: Plan e Autopilot"
description: "Use o Plan para definir uma abordagem, o Autopilot para criar a filtragem a partir de uma issue e o modo Interactive para revisar o resultado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Começamos adicionando uma pequena funcionalidade ao projeto. Mudanças maiores exigem um processo mais robusto. Felizmente, o GitHub Copilot CLI foi criado para se integrar ao fluxo de trabalho existente em uma organização e garantir que construamos as coisas certas da maneira correta. Esta é a primeira de várias lições em que você seguirá um processo típico de desenvolvimento orientado por agentes, começando por uma issue para gerar uma nova funcionalidade, validar o código e o comportamento e mesclar o resultado no projeto.

> [!NOTE]
> Você usará a mesma conversa e branch durante todo o fluxo da funcionalidade. Normalmente, seriam usadas branches ou PRs diferentes para os tipos de arquivo alterados, mas aqui seguimos um atalho para focar nos conceitos principais.

Nesta lição, você irá:

- iniciar uma nova conversa do Copilot a partir de uma issue do GitHub;
- definir os requisitos no modo Plan;
- implementar a nova funcionalidade no modo Autopilot;
- revisar o código;
- validar manualmente a funcionalidade em um navegador encaminhado.

Você também atualizará as instruções do repositório, personalizará a skill `quality-checks`, adicionará validação com MCP, criará um agente de QA e abrirá o PR da funcionalidade.

## Cenário

O catálogo da Tailspin Toys está aumentando e visitantes precisam filtrar jogos por categoria e editora. A issue do backlog descreve a funcionalidade, mas decisões como combinar categorias precisam ser acordadas antes da implementação. Você usará o modo Plan para resolver essas decisões e autorizará uma implementação limitada com o Autopilot.

## Fluxo de trabalho

A introdução de agentes de IA ao fluxo de desenvolvimento não altera os fundamentos. O fluxo típico continua semelhante a:

1. Começar com uma issue registrada.
2. Criar um plano do que será construído.
3. Construir e revisar o código.
4. Executar testes para validar o código.
5. Validar manualmente a nova funcionalidade.
6. Criar um pull request (PR).
7. Mesclar o código depois da revisão e da integração contínua.

> [!NOTE]
> Os detalhes exatos variam conforme a equipe e a organização, mas a maioria segue essa sequência.

## Modos de conversa

O **modo de conversa** controla a autonomia do agente. Pressione <kbd>Shift</kbd>+<kbd>Tab</kbd> para alternar entre os modos:

- **Interactive**: você e o agente trabalham juntos. O agente sugere alterações e aguarda sua entrada.
- **Plan**: o agente cria um plano primeiro e não pode editar os arquivos do projeto.
- **Autopilot**: o agente trabalha de forma autônoma, escrevendo código, executando testes e iterando até concluir a tarefa.

Comece no modo Plan, revise o plano e use o Autopilot para implementá-lo.

## Começar pela issue

1. Retorne ao Codespace e confirme que o repositório e o terminal estão prontos.
2. Confirme que o PR da avaliação por estrelas foi mesclado.
3. Se o terminal não estiver aberto, pressione <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
4. Atualize `main` e crie uma branch:

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Inicie o Copilot CLI:

   ```bash
   copilot --yolo
   ```

6. Pressione <kbd>Tab</kbd> duas vezes para abrir a guia **Issues**.
7. Pressione <kbd>A</kbd> para exibir todas as issues.
8. Destaque a issue **Allow users to filter games by category and publisher**.
9. Pressione <kbd>C</kbd> para adicionar a issue ao prompt e voltar à guia **Session**.

A referência `#7` permite incluir uma issue ou pull request do GitHub no contexto.

## Planejar a funcionalidade

Pressione <kbd>Shift</kbd>+<kbd>Tab</kbd> para entrar no modo Plan. Depois da referência à issue, envie:

```plaintext
Create a plan for implementing this feature.
```

Revise o plano e peça ao Copilot que revise partes que não correspondam às decisões tomadas.

## Aprovar o Autopilot

1. Selecione **Accept plan and build on autopilot (recommended)**.
2. Confirme que o indicador abaixo do prompt mostra **Autopilot**.
3. Acompanhe o Copilot enquanto ele gera código e executa testes.

> [!NOTE]
> A aprovação pode iniciar a implementação imediatamente, portanto revise o plano primeiro.

## Revisar e verificar a implementação

1. Pressione <kbd>Shift</kbd>+<kbd>Tab</kbd> para voltar ao modo Interactive.
2. Digite `/diff` e inspecione a implementação e os testes.
3. Compare o resultado com a issue e as decisões de planejamento.
4. Pressione <kbd>Esc</kbd> para sair da visualização do diff.
5. Revise os testes do projeto e peça ao Copilot que corrija falhas.

## Explorar a nova funcionalidade

Peça ao Copilot que inicie o aplicativo:

```plaintext
Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
```

Quando o Codespaces informar que a porta `4321` está disponível, selecione **Open in Browser**. Teste os filtros por categoria, editora e combinação.

## Resumo e próximos passos

Você usou diferentes modos de conversa para construir e revisar uma funcionalidade. Em seguida, use [instruções personalizadas][next-lesson] para aprofundar a geração de código.

## Recursos

- [Autopilot no GitHub Copilot CLI][autopilot]
- [Referência de comandos do Copilot CLI][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
