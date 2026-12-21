---
title: "Exercício 2 - Adicionar uma avaliação por estrelas"
description: "Use o Copilot CLI para implementar avaliações por estrelas no Tailspin Toys."
authors:
  - geektrainer
lastUpdated: 2026-10-12
---

Neste exercício, você usará o GitHub Copilot CLI para adicionar avaliações por estrelas à Tailspin Toys.

## Cenário

A equipe de Tailspin Toys deseja mostrar a avaliação de cada jogo, distinguir jogos sem avaliação e entregar a mudança em um pull request.

## Preparar o projeto

1. Em um Codespace novo ou existente, confirme que o repositório está atualizado.
2. Na raiz do repositório, crie uma branch chamada `star-rating-cli`:

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b star-rating-cli
   ```

3. Inicie o GitHub Copilot CLI:

   ```bash
   copilot --yolo
   ```

## Localizar o issue

Pressione <kbd>Tab</kbd> duas vezes para abrir a guia **Issues**, depois pressione <kbd>A</kbd> para listar todas as issues. Use as teclas de direção para selecionar a issue **Add star ratings to games**, pressione <kbd>C</kbd> para adicioná-la ao prompt e retorne à guia **Session**.

O prompt agora deve começar com o número da issue, por exemplo `#2`. Use essa referência para fornecer ao Copilot o contexto necessário.

## Implementar a avaliação

Peça ao Copilot que implemente a issue:

```plaintext
Implement the issue about star ratings. Display the existing starRating and distinguish games that have no rating. Add or update tests as needed. Run the relevant checks and prepare a pull request.
```

Revise as alterações propostas pelo Copilot. Confirme que a avaliação existente é exibida e que o estado sem avaliação é explícito, em vez de assumir um valor artificial.

## Validar no navegador

1. Peça ao Copilot que iniciem o aplicativo e informe a URL.
2. Abra o site com a porta encaminhada do Codespace.
3. Confirme que as avaliações existentes aparecem nos cards e que jogos sem avaliação não exibem um valor incorreto.
4. Peça ao Copilot que interrompa o servidor quando terminar.

## Revisar e mesclar o primeiro PR

1. Use `/diff` para revisar os arquivos alterados.
2. Confirme que os testes cobrem os estados com e sem avaliação.
3. Peça ao Copilot que crie o pull request e associe-o à issue.
4. Revise o diff e os resultados das verificações no GitHub.
5. Mescle o PR somente depois da revisão e das verificações.

## Próxima etapa

Continue para [Planejar e implementar a partir de uma issue][next-lesson].

[next-lesson]: ../3-agent-modes/
