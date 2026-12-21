---
title: "Exercício 4 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Agentes personalizados são assistentes especializados definidos por arquivos Markdown no diretório `.github/agents`. Eles permitem codificar instruções, padrões e conhecimento de domínio para tipos específicos de trabalho.

Neste exercício, você irá:

- revisar um agente personalizado existente para acessibilidade;
- usar esse agente no Copilot Chat para implementar o modo de alto contraste.

## Revisar o agente

1. Em uma branch nova baseada em `main`, abra `.github/agents/accessibility.md`.
2. Observe o frontmatter `name` e `description`.
3. Revise responsabilidades, práticas de acessibilidade e exemplos.

> [!CAUTION]
> Os campos `name` e `description` são obrigatórios no frontmatter.

## Usar o agente no Copilot Chat

1. Selecione **Agent** no seletor de agentes.
2. Selecione **Accessibility agent**.
3. Envie:

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

4. O agente explorará o código e proporá alterações.
5. Revise cada diff antes de aceitar.

> [!NOTE]
> O processo pode levar vários minutos. O agente poderá editar componentes Astro, CSS e testes.

## Resumo e próximos passos

Você criou uma branch, revisou o agente de acessibilidade e solicitou que ele implementasse o modo de alto contraste. Em seguida, [monitore e oriente o trabalho][next-lesson].

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
