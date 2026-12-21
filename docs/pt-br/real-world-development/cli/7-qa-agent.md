---
title: "Lição 7 - Criar e usar um agente de QA"
description: "Crie um agente personalizado de QA que combine requisitos da issue, a skill quality-checks e o Playwright MCP."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Você já usou a skill `quality-checks` e o Playwright MCP. Agora reunirá esses recursos em um agente personalizado com um processo de QA claramente definido.

Nesta lição, você irá:

- entender como um agente personalizado usa instruções, skills e ferramentas MCP;
- criar e revisar um perfil reutilizável de garantia de qualidade;
- selecionar o agente de QA e revisar suas conclusões.

## Criar o perfil de QA

Peça ao agente padrão que crie `.github/agents/qa.agent.md`:

```plaintext
Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

Just create the profile for now so I can review it.
```

## Inspecionar o perfil

1. Execute `/diff` e abra `.github/agents/qa.agent.md`.
2. Revise o frontmatter e confirme que `description` está presente.
3. Confirme que o agente verifica requisitos, segue instruções, executa `quality-checks` e usa Playwright MCP.
4. Confirme que ele pede autorização antes de alterar código de implementação e não confirma alterações nem abre PRs.

## Executar o QA

Ative o agente com:

```plaintext
/agent QA
```

Depois peça:

```plaintext
Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
```

Revise o relatório. Ele deve indicar os requisitos como aprovados, falhos ou bloqueados e incluir evidências.

## Resumo e próximos passos

Você criou um perfil reutilizável de QA e revisou o trabalho do agente. Em seguida, [reúna a implementação em um PR de funcionalidade][next-lesson].

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
