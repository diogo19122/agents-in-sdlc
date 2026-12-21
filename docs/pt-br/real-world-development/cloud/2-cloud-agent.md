---
title: "Exercício 2 - Agente de nuvem do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

O agente de nuvem do GitHub Copilot pode realizar tarefas em segundo plano de maneira semelhante a um desenvolvedor humano. Você pode atribuir uma issue do GitHub ao Copilot. Depois, ele cria um pull request em rascunho, configura um ambiente e começa a trabalhar. É possível acompanhar a sessão durante a execução ou depois da conclusão e, quando o resultado estiver pronto para revisão, o Copilot menciona você no pull request.

Neste exercício, você:

- personalizará o ambiente usado para gerar código;
- atribuirá issues ao Copilot;
- revisará o progresso e o pull request criado.

## Importância de instruções bem delimitadas

Não há uma maneira de o Copilot substituir o pensamento. Até tarefas aparentemente simples podem ter complexidade. Portanto, delimite bem as tarefas destinadas ao agente de nuvem e trate-o como um pair programmer de IA. Trabalhe em etapas, aprenda, experimente e ajuste o plano conforme necessário.

## Ambiente de desenvolvimento

O agente usa GitHub Actions como ambiente. O arquivo `.github/workflows/copilot-setup-steps.yml` executa etapas de preparação antes que o agente comece:

```yaml
name: "Copilot Setup Steps"

on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"
      - name: Install JavaScript dependencies
        run: npm ci
      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium
      - name: Set up the database
        run: npm run db:setup
```

## Adicionar documentação

As tarefas de documentação são bons candidatos para delegar ao agente de nuvem.

1. Navegue até o repositório no github.com.
2. Selecione **Issues** e depois **New issue**.
3. Selecione **Blank issue**.
4. Defina o título como `Code lacks documentation`.
5. Use esta descrição:

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

6. Selecione **Create**.
7. À direita, selecione **Assign to Copilot**.
8. Selecione **Assign**.

Aguarde a criação do pull request e revise a lista de tarefas, o diff e a sessão do Copilot.

## Adicionar jogos relacionados

Crie outro issue para a página de detalhes dos jogos:

```markdown
We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing.

- Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game.
- Show a "Related games" section on the game details page that uses the helper.
- Handle the case where a game has no related games.
- Add unit tests for the new helper.
- Before creating the PR, ensure all tests pass.
```

Atribua esse issue ao Copilot. O agente trabalhará em segundo plano enquanto você continua os exercícios.

## Resumo e próximos passos

Você personalizou o ambiente do agente, atribuiu issues e viu como o agente cria resultados assíncronos. Em seguida, explore [agentes personalizados][next-lesson].

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
