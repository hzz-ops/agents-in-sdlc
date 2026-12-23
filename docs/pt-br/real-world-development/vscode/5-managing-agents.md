---
title: "Exercício 5 - Monitorar e gerenciar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Agentes personalizados][previous-lesson] |
|:--|

No modo de agente, o GitHub Copilot trabalha de forma autônoma: explora a base de código, propõe alterações, edita arquivos e executa comandos. Como isso acontece em tempo real no computador, o Copilot Chat do VS Code mostra as chamadas de ferramentas e as edições conforme ocorrem. Você pode revisar cada diff, aceitar ou rejeitar alterações e orientar a conversa com prompts de acompanhamento sem sair do editor.

Neste exercício, você vai:

- acompanhar o trabalho do agente de acessibilidade em tempo real;
- revisar e aceitar as edições propostas;
- orientar o agente durante a sessão para adicionar um controle do modo claro junto ao modo de alto contraste.

## Cenário

O agente personalizado de acessibilidade do [Exercício 4][previous-lesson] está implementando o modo de alto contraste. Durante o trabalho, a equipe de design pediu também um controle do modo claro para pessoas que consideram o tema padrão escuro demais. Em vez de começar uma nova conversa, você ampliará a sessão existente.

## Acompanhe o progresso do Copilot

A visualização Copilot Chat mostra cada etapa do agente: os arquivos explorados, os comandos executados e as edições propostas. Cada edição aparece na conversa com um diff e controles **Keep** e **Undo**.

1. Volte à visualização Copilot Chat do Exercício 4.
2. Acompanhe as chamadas de ferramentas, leituras e edições de arquivos e os comandos de terminal solicitados.
3. Quando uma edição aparecer, selecione **Keep** para aceitá-la ou **Undo** para revertê-la e pedir outra tentativa.
4. Abra **Files changed** no topo do chat para ver todos os arquivos alterados na sessão.

> [!NOTE]
> Se uma ferramenta solicitar permissão, por exemplo, para executar um comando de terminal, o agente pausará e mostrará **Allow**. Aprove apenas comandos com os quais você se sente confortável.

5. Aguarde o agente concluir o modo de alto contraste. Ele apresentará uma mensagem final que resume as alterações.

## Oriente o agente para adicionar o modo claro

Agora, amplie a mesma conversa para adicionar um controle do modo claro. Como é a mesma sessão, o agente mantém o contexto das alterações anteriores, dos componentes e do padrão de armazenamento local.

1. Envie este prompt de acompanhamento:

   ```plaintext
   Bom trabalho! Agora adicione um controle do modo claro junto ao controle de alto contraste. O modo claro deve seguir o mesmo padrão, persistir no armazenamento local e estar disponível na mesma área da interface. As pessoas devem poder ativar o alto contraste e o modo claro de forma independente.
   ```

2. O agente continuará o trabalho, explorando as alterações já feitas e propondo a implementação do modo claro.
3. Revise cada nova edição e selecione **Keep** ou **Undo**.
4. Se o agente seguir uma direção indesejada, como refatorar os controles de modo, interrompa-o com **Stop** ao lado do campo de entrada e envie uma orientação mais clara.

> [!TIP]
> Orientar uma sessão em andamento é mais rápido do que começar de novo. Peça ajustes, como simplificar o CSS usando variáveis, corrija a abordagem sem adicionar um terceiro controle ou amplie o escopo para incluir atalhos de teclado.

## Revise o conjunto de alterações

Antes do commit, revise o trabalho do agente:

1. Abra **Source Control** no VS Code.
2. Revise todos os arquivos alterados. Você deverá ver atualizações nos componentes Astro, estilos e testes relacionados.
3. Abra alguns arquivos e examine os diffs. Confirme se as práticas de acessibilidade do agente foram seguidas: atributos ARIA, navegação pelo teclado, HTML semântico e persistência no armazenamento local.
4. Quando estiver satisfeito, prepare e faça commit das alterações no painel Source Control. Você as publicará na [próxima lição][next-lesson].

## Resumo e próximos passos

Você usou o modo de agente do Copilot Chat para acompanhar e orientar uma sessão em andamento: revisou cada edição, aceitou ou rejeitou alterações e enviou prompts de acompanhamento sem perder o contexto.

Nesta lição, você acompanhou o trabalho em tempo real, aceitou ou rejeitou edições e orientou a sessão com prompts de acompanhamento. Na [próxima lição][next-lesson], publicará o trabalho de acessibilidade em um pull request e revisará as alterações produzidas pelo agente personalizado local durante o laboratório.

## Recursos

- [Copilot Chat no VS Code][copilot-chat-vscode]
- [Usar o modo de agente][agent-mode]

---

| [← Lição anterior: Agentes personalizados][previous-lesson] | [Próxima lição: Iterar sobre o trabalho do Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
