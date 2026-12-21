---
title: "Exercício 1 - Instruções personalizadas (agente de nuvem)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

O contexto é essencial ao trabalhar com IA generativa. Arquivos de instruções permitem indicar ao Copilot não apenas *o que* você deseja, mas *como* o trabalho deve ser realizado.

Neste exercício, você:

- explorará como contexto específico do projeto, padrões de código e documentação chegam ao Copilot;
- adicionará um novo padrão global ao `.github/copilot-instructions.md`.

## Arquivos de instruções

O arquivo `.github/copilot-instructions.md` fornece contexto global ao Copilot. Os arquivos `.github/instructions/*.instructions.md` fornecem orientações específicas para tipos de arquivo ou tarefas.

> [!NOTE]
> O Copilot Chat, o Copilot CLI e o agente de nuvem usam instruções do repositório e arquivos com frontmatter `applyTo`.

## Adicionar um padrão ao repositório

1. Abra `.github/copilot-instructions.md`.
2. Localize a seção **Code formatting requirements**.
3. Adicione abaixo das regras existentes:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Salve o arquivo.

## Confirmar as alterações

Crie um branch, confirme a atualização e abra um pull request:

```bash
git checkout -b custom-instructions-cloud
git add .github/copilot-instructions.md
git commit -m "Add doc comment and file-header standards to copilot instructions"
git push -u origin custom-instructions-cloud
```

Mescle o pull request em `main`. O agente de nuvem lerá essa instrução ao trabalhar nas issues atribuídas a ele.
