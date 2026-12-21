---
title: "Exercício 5 - Monitorar e gerenciar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

No modo agente, o Copilot mostra os arquivos explorados, os comandos executados e as alterações propostas. Cada diff aparece no chat com controles **Keep** e **Undo**.

Neste exercício, você irá:

- monitorar o agente de acessibilidade;
- aceitar ou rejeitar alterações;
- orientar a sessão para adicionar o modo claro.

## Monitorar o progresso

1. Retorne ao Copilot Chat da lição anterior.
2. Observe os comandos e arquivos examinados pelo agente.
3. Revise cada diff:
   - selecione **Keep** para aceitar;
   - selecione **Undo** para reverter.
4. Se uma ferramenta pedir permissão para executar um comando, aprovar somente o que estiver confortável.
5. Aguarde o agente concluir o modo de alto contraste.

## Adicionar o modo claro

Continue na mesma conversa e envie:

```plaintext
Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
```

Revise cada nova alteração. Use **Keep** ou **Undo** e, se necessário, interrompa o agente e envie uma instrução mais clara.

## Revisar o conjunto de alterações

Antes de confirmar:

1. Abra o painel **Source Control**.
2. Revise todos os arquivos alterados.
3. Confira atributos ARIA, navegação por teclado, HTML semântico e persistência no armazenamento local.
4. Confirme os diffs dos componentes, estilos e testes.

## Resumo e próximos passos

Você monitorou uma sessão ativa, aceitou ou rejeitou edições e usou prompts de acompanhamento para ampliar o trabalho. Em seguida, [iterar sobre o trabalho do Copilot][next-lesson].

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
