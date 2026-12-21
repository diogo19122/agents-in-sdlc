---
title: "Lição 6 - Validar a funcionalidade com Playwright MCP"
description: "Configure o Playwright MCP no Copilot CLI e use-o para explorar a funcionalidade de filtragem em um navegador."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Escrever código é apenas uma parte do trabalho. Também é necessário lidar com dados, serviços externos e novas capacidades disponíveis ao Copilot. É aqui que entram os servidores MCP. Eles permitem que o Copilot vá além dos recursos integrados à CLI.

Nesta lição, você irá:

- entender o Model Context Protocol (MCP) e como o Copilot CLI o utiliza;
- adicionar o servidor MCP do Playwright, caso ainda não esteja disponível;
- pedir ao agente que controle um navegador e explore a funcionalidade.

## O que é MCP?

O [Model Context Protocol (MCP)][mcp-blog-post] permite que agentes de IA se comuniquem com ferramentas e serviços externos em tempo real.

Os servidores MCP atuam como uma ponte entre o agente e ferramentas externas. Entre os servidores mais conhecidos estão:

- **[Servidor MCP do GitHub][github-mcp]**: gerencia repositórios, issues e pull requests;
- **[Servidor MCP do Playwright][playwright-mcp-server]**: fornece automação de navegador.

> [!CAUTION]
> Trate servidores MCP como qualquer outra dependência. Antes de usá-los, revise o código-fonte, confirme o publicador e considere os riscos de segurança.

## Adicionar o servidor MCP do Playwright

Se o servidor ainda não estiver disponível, adicione-o:

1. Abra a caixa de diálogo com `/mcp add`.
2. Defina o nome como `playwright`.
3. Selecione o tipo **STDIO**.
4. Em **Command**, cole:

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

5. Pressione <kbd>Control</kbd>+<kbd>S</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>S</kbd> (Windows/Linux) para salvar.

## Explorar a funcionalidade com Playwright

Peça ao Copilot que valide o recurso no navegador:

```plaintext
Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
```

O Copilot iniciará o aplicativo, usará o Playwright para interagir com o site e fornecerá um relatório.

## Resumo e próximos passos

Você configurou e usou o servidor MCP do Playwright no navegador. Em seguida, [crie um agente personalizado de QA][next-lesson].

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
