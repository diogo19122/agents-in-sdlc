---
title: "Exercício 3 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Agentes personalizados são assistentes especializados definidos por arquivos Markdown no diretório `.github/agents`. Eles combinam instruções, padrões e conhecimento de domínio para orientar o Copilot em tipos específicos de trabalho.

## Cenário

A equipe de Tailspin Toys deseja adicionar um modo de alto contraste acessível ao site.

1. Abra `.github/agents/accessibility.md`.
2. Revise o frontmatter `name` e `description`.
3. Examine as responsabilidades principais, as práticas de acessibilidade e os exemplos de código.

> [!CAUTION]
> Os campos `name` e `description` são obrigatórios no frontmatter de um agente personalizado.

## Criar e atribuir um issue

1. Abra **Issues** no repositório.
2. Crie um issue com o título `Add high contrast mode to website`.
3. Solicite um alternador de alto contraste que persista a preferência no armazenamento local do navegador.
4. Selecione **Assign to Copilot** e escolha **Accessibility agent**.

O Copilot trabalhará em segundo plano e criará uma sessão que você poderá monitorar.

## Resumo e próximos passos

Você viu como agentes personalizados encapsulam responsabilidades de domínio e como selecionar um ao atribuir uma issue.

Em seguida, monitore e oriente a sessão na [página de agentes][next-lesson].

[next-lesson]: ../4-managing-agents/
