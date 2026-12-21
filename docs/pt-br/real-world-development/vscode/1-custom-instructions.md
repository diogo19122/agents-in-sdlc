---
title: "Exercício 1 - Instruções personalizadas (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

O contexto é essencial ao trabalhar com IA generativa. Se uma tarefa precisar ser executada de uma determinada maneira — ou houver informações importantes que o Copilot deba conhecer — esse contexto precisa ser acessível. A principal forma de compartilhá-lo são os [arquivos de instruções][instruction-files], que orientam a geração de código.

Neste exercício, você irá:

- explorar como contexto específico do projeto, padrões de programação e documentação chegam ao Copilot por meio de instruções personalizadas e arquivos específicos por caminho;
- gerar a primeira parte dos dados de filtragem com as instruções atuais;
- adicionar um novo padrão global em `.github/copilot-instructions.md`;
- repetir o mesmo prompt e observar o código assumir o novo padrão;
- confirmar as instruções e a parte da filtragem em `main`.

> [!CAUTION]
> O código gerado pode divergir dos padrões definidos. O Copilot é probabilístico. O objetivo é observar a tendência após atualizar as instruções, não igualar a saída caractere por caractere.

## Arquivos de instruções

Como toda equipe de desenvolvimento bem estruturada, a Tailspin Toys mantém diretrizes e requisitos:

- a camada de dados sempre precisa de testes unitários;
- a interface deve usar modo escuro e uma aparência moderna;
- a documentação deve usar comentários TSDoc;
- cada arquivo deve começar com um bloco de comentário que descreva sua finalidade.

### Instruções personalizadas

Há dois tipos:

- `.github/copilot-instructions.md`, enviado ao Copilot em todas as solicitações do repositório;
- `.github/instructions/*.instructions.md`, usado para tarefas ou tipos de arquivo específicos.

> [!NOTE]
> Ao trabalhar no IDE, os arquivos de instruções são usados apenas para geração de código no Copilot Chat.
>
> O Copilot Chat, o Copilot CLI e o agente de nuvem usam instruções do repositório e arquivos `*.instructions.md` com frontmatter `applyTo`.

## Explorar os arquivos de instruções

1. Abra `.github/copilot-instructions.md`.
2. Observe a descrição do projeto e as seções **Agent notes**, **Code standards**, **Scripts** e **Repository Structure**.
3. Abra `.github/instructions` e examine os arquivos para Astro, Drizzle, testes e outros.
4. Abra `.github/instructions/unit-tests.instructions.md`. O campo `applyTo` determina quais arquivos correspondem à instrução.
5. Abra `.github/instructions/drizzle.instructions.md` e observe os links para outras instruções e arquivos do projeto.

## Criar uma branch

1. Retorne ao codespace.
2. Abra um novo terminal.
3. Crie e mude para uma branch:

   ```bash
   git checkout -b custom-instructions
   ```

## Usar o Copilot antes de atualizar as instruções

> [!TIP]
> **Abrir o Copilot Chat**
>
> Feche as abas anteriores, abra o painel do Copilot Chat e selecione **New Chat**.

1. Feche as abas abertas que não sejam relevantes.
2. Abra `src/lib/publishers.ts`.
3. Selecione **Agent** no seletor de agentes.
4. Envie:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Revise o código gerado. O helper deverá receber um cliente `db` e retornar um array tipado.
6. Observe que o código pode não incluir comentários TSDoc ou cabeçalhos de arquivo.

> [!CAUTION]
> O Copilot pode adicionar comentários mesmo sem uma instrução específica. Nesse caso, a tendência após a atualização das instruções ainda é o ponto relevante.

## Adicionar um novo padrão

1. Reabra `.github/copilot-instructions.md`.
2. Localize **Code formatting requirements**.
3. Adicione abaixo das orientações existentes:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Salve o arquivo.

## Repetir o prompt

1. Inicie uma nova conversa no Copilot Chat.
2. Abra novamente `src/lib/publishers.ts`.
3. Envie o mesmo prompt:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. Confira se o arquivo abre com um bloco de comentário semelhante a:

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. Confira se a função inclui um comentário TSDoc semelhante a:

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

## Confirmar as alterações

1. Abra um novo terminal.
2. Confirme que as instruções e o helper estão presentes:

   ```bash
   git status
   ```

3. Adicione, confirme e envie:

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   git commit -m "Add doc comment standards and publishers helper foundation"
   git push -u origin custom-instructions
   ```

Crie um pull request da branch atual e mescle-o em `main` depois da revisão.

## Resumo e próximos passos

Você viu como o Copilot utiliza arquivos de instruções e aplicou um novo padrão ao projeto. Depois, use o [modo agente][next-lesson] para implementar uma funcionalidade em várias áreas.

## Recursos

- [Arquivos de instruções personalizadas do GitHub Copilot][instruction-files]
- [Boas práticas para criar instruções personalizadas][instructions-best-practices]
- [Cinco dicas para escrever instruções melhores][copilot-instructions-five-tips]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
