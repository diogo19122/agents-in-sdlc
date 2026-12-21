---
title: "Exercício 3 - Testar seu recurso com o servidor MCP Playwright"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

O modo agente pode trabalhar além do editor quando conectado a ferramentas externas. O Model Context Protocol (MCP) é o padrão usado pelo Copilot para se comunicar com essas ferramentas.

Neste exercício, você irá:

- adicionar o servidor MCP do Playwright;
- testar a funcionalidade de filtragem em um navegador;
- publicar a branch e criar um pull request.

## Configuração do MCP

O arquivo `.vscode/mcp.json` configura os servidores disponíveis no workspace.

```json
{
  "servers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/"
    },
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest", "--headless"]
    }
  }
}
```

O servidor `github` já pode estar configurado. Adicione o servidor `playwright` ao lado dele e salve o arquivo.

Selecione **Start** acima da entrada do Playwright e confirme a confiança no servidor.

> [!NOTE]
> O Playwright já pode estar instalado no projeto. Caso o navegador esteja ausente, o Copilot poderá executar `npx playwright install chromium`.

## Testar a funcionalidade

Com o aplicativo em execução em `http://localhost:4321`, envie:

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates.
3. Clear it, then apply a publisher filter.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Leia o resumo do Copilot contra os critérios de aceitação da issue.

## Publicar a branch

1. Abra o painel **Source Control**.
2. Revise as alterações propostas.
3. Selecione **+** para preparar.
4. Use **Sparkle** para gerar uma mensagem de commit.
5. Selecione **Publish** para enviar a branch.

## Criar o pull request

No Copilot Chat, peça ao agente que encontre a issue relacionada à filtragem e crie um PR para a branch atual:

```plaintext
Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
```

Não mescle o pull request ainda.

## Resumo e próximos passos

Você adicionou o Playwright MCP, testou filtros em um navegador real e criou um pull request. Em seguida, [crie um agente personalizado][next-lesson].

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
