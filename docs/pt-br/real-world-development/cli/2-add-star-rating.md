---
title: "Lição 2 - Adicionar avaliações por estrelas: uma melhoria rápida"
description: "Use o Copilot CLI para fazer uma pequena alteração nos cartões de jogos, revise-a no navegador encaminhado e integre-a no seu primeiro pull request."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Agora que você instalou o Copilot CLI e iniciou uma conversa, faça sua primeira alteração no projeto. O escopo será pequeno: os jogos já têm avaliações por estrelas nos dados, mas elas ainda não aparecem nos cartões da página inicial. Peça ao agente para exibi-las, revise a alteração e integre-a no seu primeiro pull request.

Nesta lição, você vai:

- iniciar uma conversa focada do Copilot em uma branch de recurso.
- pedir ao agente para fazer uma pequena alteração no projeto.
- revisar a alteração com `/diff`.
- executar o aplicativo e confirmar a mudança no navegador encaminhado.
- abrir e integrar seu primeiro pull request.

## Cenário

Cada jogo do Tailspin Toys pode ter uma avaliação por estrelas, que já aparece na página de detalhes. Os cartões da página inicial mostram o título, a categoria, a publicadora e a descrição, mas não a avaliação. Como primeiro exercício, peça ao agente para exibir a avaliação existente em cada cartão: uma alteração pequena e independente, ideal para iniciar sua sessão.

## Anatomia de uma conversa

Uma **conversa** é o espaço em que você trabalha com o Copilot CLI em uma tarefa. Diferentemente do aplicativo Copilot, uma conversa normal da CLI usa o repositório e a branch atualmente selecionados no terminal, em vez de criar uma worktree. As conversas salvas permitem retomar o diálogo; os arquivos e a branch permanecem como estado Git normal no disco.

Na conversa, você verá seus prompts e as respostas do agente, a atividade de ferramentas enquanto ele explora e edita arquivos e as alterações que poderá inspecionar com `/diff`.

## Inicie uma conversa e solicite a alteração

1. Volte ao Codespace.
2. Se o terminal não estiver aberto, pressione <kbd>Control</kbd>+<kbd>`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux).
3. Inicie o Copilot, caso ainda não esteja em execução:

   ```bash
   copilot --yolo
   ```

4. Inicie uma nova sessão com `/new` e pressione <kbd>Enter</kbd>.
5. Envie este prompt:

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

O Copilot explorará o projeto, localizará os arquivos que exibem os detalhes dos jogos e criará o código necessário. Você adicionou um recurso com o Copilot CLI.

## Revise o diff

Revise todas as alterações geradas por IA antes de integrá-las, mesmo quando forem pequenas.

1. Digite `/diff` e inspecione cada arquivo alterado.
2. Confirme se os cartões mostram a avaliação numérica quando ela existe e `No rating yet` quando `starRating` é `null`.
3. Confirme se os testes cobrem os dois estados.
4. Revise os resultados das verificações executadas pelo Copilot e peça a correção de eventuais falhas.
5. Depois da revisão, pressione <kbd>Esc</kbd> para sair da tela de diff.

> [!NOTE]
> Como todas as ferramentas de IA generativa, o Copilot é probabilístico. Seu código pode ser diferente do exemplo. Revise o comportamento em vez de esperar uma implementação idêntica.

## Verifique as alterações

Não basta ler o código e presumir que funciona. Peça ao Copilot para iniciar o site e examine a interface no navegador encaminhado pelo Codespaces.

1. Peça ao Copilot para iniciar o aplicativo:

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. Quando o Codespaces indicar que a porta `4321` está disponível, selecione **Open in Browser**.
3. Confirme se os cartões exibem avaliações de até cinco estrelas.
4. Volte ao Copilot e peça para parar o servidor que iniciou:

   ```plaintext
   Stop the development server you started.
   ```

## Abra e integre seu primeiro pull request

Agora que o recurso está pronto, crie um pull request (PR) para integrá-lo ao projeto.

1. Peça ao agente padrão para fazer commit da alteração:

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. Digite `/pr create`. O Copilot CLI enviará o commit existente ao criar o PR e exibirá a URL.
3. Abra o PR selecionando a URL exibida pelo Copilot CLI enquanto mantém pressionada a tecla <kbd>Command</kbd> (Mac) ou <kbd>Ctrl</kbd> (Windows/Linux).
4. Revise os arquivos alterados e as verificações.
5. Quando estiver tudo pronto, selecione **Merge pull request** e confirme o merge.
6. Volte ao Codespace e saia do Copilot CLI com `/exit`.
7. Atualize sua branch `main` local:

   ```bash
   git checkout main
   git pull
   ```

## Resumo e próximos passos

Parabéns, você entregou sua primeira alteração usando o GitHub Copilot CLI. Você:

- iniciou uma conversa focada em uma branch de recurso.
- orientou o agente para fazer uma pequena alteração nos cartões.
- revisou a alteração com `/diff`.
- executou o aplicativo e confirmou a avaliação no navegador encaminhado.
- abriu e integrou seu primeiro pull request.

Na próxima lição, você vai [começar pela issue de filtragem e usar os modos Plan e Autopilot][next-lesson] para criar um recurso maior.

## Recursos

- [Sobre o GitHub Copilot CLI][about-copilot-cli]
- [Referência de comandos do Copilot CLI][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
