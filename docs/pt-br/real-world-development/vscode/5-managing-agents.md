---
title: "Exercício 5 - Monitorar e gerenciar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

No modo de agente, o GitHub Copilot trabalha de forma autônoma: explora o código, propõe alterações, edita arquivos e executa comandos. Como o trabalho acontece em tempo real no seu computador, o Copilot Chat no VS Code mostra cada chamada de ferramenta e edição de arquivo. Você pode revisar diffs, aceitar ou rejeitar alterações e orientar a conversa com novos prompts sem sair do editor.

Neste exercício, você vai:

- monitorar em tempo real o trabalho do agente de acessibilidade.
- revisar e aceitar as alterações propostas.
- orientar o agente durante a sessão para adicionar uma alternância para o modo claro junto com o alto contraste.

## Cenário

O agente personalizado de acessibilidade do [Exercício 4][previous-lesson] está implementando o modo de alto contraste. Durante o trabalho, a equipe de design pediu também uma opção para o modo claro, destinada a pessoas que consideram o tema padrão escuro demais. Em vez de iniciar outra conversa, você direcionará a sessão existente para ampliar o trabalho.

## Monitore o progresso do Copilot

A exibição Copilot Chat mostra as etapas do agente, incluindo os arquivos que explora, os comandos executados e as edições propostas. Cada edição aparece na conversa com um diff e os controles **Keep** e **Undo**.

1. Volte à exibição Copilot Chat do Exercício 4.
2. Enquanto o agente trabalha, acompanhe as chamadas de ferramentas, leituras e edições de arquivos e os comandos do terminal.
3. Quando o agente propuser uma edição:
   - selecione **Keep** para aceitar a alteração;
   - selecione **Undo** para desfazê-la e pedir outra tentativa.
4. Abra **Files changed** na parte superior do chat para ver todos os arquivos alterados.

> [!NOTE]
> Se uma chamada pedir permissão, por exemplo para executar um comando do terminal, o agente pausará e exibirá **Allow**. Aprove somente os comandos que você considerar seguros.

5. Aguarde o agente terminar de implementar o modo de alto contraste. Ele apresentará um resumo das alterações.

## Oriente o agente para adicionar o modo claro

Agora que o modo de alto contraste está implementado, amplie a mesma conversa para adicionar um controle do modo claro. Como você continuará na mesma sessão, o agente terá o contexto das alterações anteriores, dos componentes e estilos usados e do padrão de armazenamento local.

1. Envie este prompt de acompanhamento no Copilot Chat:

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. O agente examinará o trabalho existente e proporá alterações para adicionar o modo claro.
3. Revise cada edição e use **Keep** ou **Undo**.
4. Se o agente seguir uma direção indesejada, por exemplo, refatorar os controles de maneira que você não queira, interrompa-o com **Stop** ao lado da entrada do chat e envie um esclarecimento.

> [!TIP]
> É mais rápido orientar uma sessão em andamento do que começar de novo. Peça ajustes ("simplifique o CSS e use variáveis CSS em vez de duplicar seletores"), corrija a abordagem ("não adicione um terceiro controle; integre o modo claro ao painel de configurações atual") ou amplie o escopo ("adicione atalhos de teclado para os dois controles").

## Revise o conjunto de alterações

Antes de fazer commit, revise tudo que o agente alterou.

1. Abra a exibição **Source Control** no VS Code.
2. Revise a lista completa de arquivos modificados. Ela deve incluir componentes Astro, estilos e testes relacionados.
3. Abra alguns arquivos e examine os diffs. Confirme se as práticas de acessibilidade do agente estão presentes: atributos ARIA, navegação pelo teclado, HTML semântico e persistência no armazenamento local.
4. Quando estiver satisfeito, prepare e faça commit das alterações na exibição Source Control. Você as publicará na próxima lição.

## Resumo e próximos passos

Você usou o modo de agente do Copilot Chat para monitorar e orientar uma sessão em andamento, revisando cada edição, aceitando ou rejeitando alterações e enviando prompts de acompanhamento sem perder o contexto.

Nesta lição, você:

- monitorou o trabalho do agente em tempo real.
- aceitou e rejeitou edições individuais.
- direcionou uma sessão em andamento com prompts de acompanhamento.

Na [próxima lição][next-lesson], você publicará o trabalho de acessibilidade em um pull request e revisará as alterações produzidas pelo agente personalizado local durante o laboratório.

## Recursos

- [Copilot Chat no VS Code][copilot-chat-vscode]
- [Usar o modo de agente][agent-mode]

---

| [← Lição anterior: Agentes personalizados][previous-lesson] | [Próxima lição: Iterar no trabalho do Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
