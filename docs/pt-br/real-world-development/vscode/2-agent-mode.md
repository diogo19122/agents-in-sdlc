---
title: "Exercício 2 - Adicionar funcionalidades com o modo agente do Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Mesmo atualizações simples podem exigir alterações em vários arquivos e a execução de testes. O modo agente do Copilot trabalha de forma mais autônoma no IDE: explora a estrutura do projeto, aplica alterações coordenadas, executa tarefas e corrige erros encontrados.

Neste exercício, você aprenderá a:

- fazer o modo agente identificar arquivos relevantes;
- implementar uma funcionalidade em várias partes da interface e da camada de dados;
- revisar alterações e testes antes do merge.

> [!NOTE]
> O modo agente trabalha no IDE, permitindo ciclos rápidos de interação. O agente de nuvem trabalha de forma assíncrona por meio de issues e pull requests.

## Cenário

À medida que o catálogo cresce, usuários precisam filtrar jogos por categoria e editora. O helper de editoras já foi criado na lição anterior.

## Executar o site

1. Retorne ao codespace na branch `main`.
2. Abra um terminal.
3. Crie uma branch:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Inicie o site:

   ```bash
   npm run dev
   ```

5. Abra o endereço exibido pelo servidor Astro.

## Explorar o backlog

No Copilot Chat, selecione **Agent** e envie:

```plaintext
Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
```

Selecione **Continue** para executar o comando e revise a lista gerada.

## Revisar as instruções da interface

Abra `.github/instructions/ui.instructions.md` e observe:

- a arquitetura do projeto;
- princípios de design de componentes;
- padrões de testabilidade e acessibilidade;
- links para instruções de Astro, Tailwind CSS e Drizzle.

## Implementar a funcionalidade

1. Selecione **Add Context**, depois **Instructions**, e escolha **ui**.
2. Confirme que **Agent** está selecionado.
3. Envie:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

4. Acompanhe o agente enquanto ele localiza helpers, componentes e testes.
5. Permita a execução dos testes quando solicitado.
6. Revise o código gerado e confirme que a interface usa os dados de filtragem.

O agente pode exigir várias passagens entre código e testes até que tudo funcione.

> [!CAUTION]
> Sempre revise o código gerado por Copilot ou outras ferramentas de IA.

Depois de confirmar que tudo funciona no navegador, selecione **Keep** no Copilot Chat.

## Resumo e próximos passos

Você viu como o modo agente implementa funcionalidades em várias áreas do projeto. Em seguida, [teste a funcionalidade com o Playwright MCP][next-lesson].

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
