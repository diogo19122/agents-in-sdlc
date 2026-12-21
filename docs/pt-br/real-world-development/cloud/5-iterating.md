---
title: "Exercício 5: Iterar sobre o trabalho do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Durante este workshop, você atribuiu ao Copilot tarefas de documentação, jogos relacionados e recursos de acessibilidade. Agora revise as alterações e, quando necessário, solicite correções.

> [!NOTE]
> Os recursos gerados por IA devem passar pelo mesmo processo normal de revisão e DevOps usado para código escrito manualmente.

## Revisar a documentação gerada

1. Abra o pull request gerado para adicionar documentação.
2. Selecione a guia **Files changed**.
3. Procure comentários TSDoc, convenções TypeScript e cabeçalhos de arquivo.
4. Revise as alterações e confirme que correspondem às instruções do repositório.
5. Se houver workflows aguardando aprovação, selecione **Approve and run workflows**.

## Solicitar alterações ao Copilot

Você pode marcar `@copilot` em comentários no pull request ou em comentários no código. Solicite, por exemplo:

- cabeçalhos de comentário no início dos arquivos;
- comentários TSDoc em arquivos TypeScript e Astro;
- um README que descreva a estrutura do aplicativo Astro.

Depois que o Copilot concluir uma nova sessão, revise o novo commit na guia **Files changed**.

## Revisar a funcionalidade de jogos relacionados

1. Abra o PR criado para a funcionalidade de jogos relacionados.
2. Selecione **Files changed**.
3. Revise o helper de dados e o componente da página de detalhes.
4. Confirme os testes unitários e execute manualmente a funcionalidade em uma branch, se necessário:

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

## Revisar os recursos de acessibilidade

O PR deve incluir o modo de alto contraste e o modo claro solicitado.

Revise:

- os componentes de alternância;
- o uso de armazenamento local;
- as alterações CSS;
- atributos ARIA e navegação por teclado;
- o JavaScript ou TypeScript que controla os modos.

Depois da revisão, aprovar os workflows e aguarde as verificações do projeto. Teste os modos no navegador e confirme que a preferência persiste após recarregar a página.

## Próximos passos

Use o mesmo processo em issues reais do seu repositório. Continue com os workshops de [VS Code][vscode], [CLI][cli] ou [aplicativo][app].

[previous-lesson]: ../4-managing-agents/
[vscode]: ../../vscode/
[cli]: ../../cli/
[app]: ../../app/
