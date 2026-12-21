---
title: "Lição 4 - Orientar o Copilot com instruções personalizadas"
description: "Explore instruções do repositório, adicione um padrão de documentação e aplique-o ao código da filtragem."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

O contexto é essencial ao trabalhar com IA generativa. Se uma tarefa precisar ser feita de uma maneira específica, essa orientação deve estar disponível ao Copilot. Os [arquivos de instruções][instruction-files] descrevem não apenas *o que* o código deve fazer, mas *como* ele deve ser estruturado.

Nesta lição, você irá:

- explorar como instruções do repositório e arquivos específicos por caminho chegam ao agente;
- atualizar o arquivo de instruções para garantir os padrões de programação;
- observar o impacto dos arquivos de instruções no código.

## Cenário

Como toda boa equipe de desenvolvimento, a Tailspin Toys tem diretrizes e requisitos para suas práticas:

- comentários devem explicar intenção e decisões não óbvias;
- funções exportadas em `db/` e `src/lib/` devem documentar propósito, parâmetros e retornos com TSDoc/JSDoc;
- componentes Astro reutilizáveis devem documentar seus contratos `Props`;
- a formatação e o lint existentes devem ser preservados.

## Arquivos de instruções

As instruções personalizadas permitem fornecer contexto e preferências ao Copilot. Há dois tipos:

- `.github/copilot-instructions.md`, aplicado a **todas** as solicitações do repositório;
- `.github/instructions/*.instructions.md`, aplicado a linguagens, tipos de arquivo ou tarefas específicas.

## Explorar os arquivos de instruções

1. Abra `.github/copilot-instructions.md` no editor do Codespaces.
2. Observe a descrição do projeto e as orientações de código.
3. Abra `.github/instructions` e explore os arquivos para Astro, Drizzle, testes e outros.
4. Abra `.github/instructions/unit-tests.instructions.md` e observe o campo `applyTo`.
5. Abra `.github/instructions/drizzle.instructions.md` e observe os links para outros arquivos e exemplos do projeto.

## Atualizar as instruções

Em `.github/copilot-instructions.md`, localize **Code formatting guidance** e adicione como último item:

```markdown
- All new TypeScript should contain TSDocs comments for documentation purposes.
```

## Usar a orientação atualizada

1. Se a conversa de filtragem ainda estiver aberta, digite `/exit`.
2. Na raiz do repositório, na branch `game-filters-cli`, execute:

   ```bash
   copilot --resume
   ```

3. Se solicitado, selecione a conversa de filtragem.
4. Solicite a atualização:

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

5. Execute `/diff` e revise os arquivos TypeScript. Confirme os novos comentários TSDoc.

## Resumo e próximos passos

Você viu como o Copilot CLI utiliza os arquivos de instruções e aplicou um novo padrão à funcionalidade.

Em seguida, [personalize e execute a skill reutilizável `quality-checks`][next-lesson].

## Recursos

- [Adicionar instruções personalizadas ao Copilot CLI][instruction-files]
- [Suporte a instruções personalizadas][custom-instructions-support]
- [Boas práticas para criar instruções personalizadas][instructions-best-practices]
- [Awesome Copilot — coleção de arquivos de instruções e recursos][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
