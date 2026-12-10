---
title: "Lição 3 - Modos de agente: Plan e Autopilot"
description: "Use Plan para concordar com uma abordagem, Autopilot para implementar a filtragem com base em uma issue e Interactive para revisar o resultado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Começamos adicionando um pequeno recurso ao projeto. Alterações maiores exigem um processo mais completo. O GitHub Copilot CLI foi criado para funcionar com o fluxo de trabalho da organização e ajudar você a implementar as alterações certas da maneira certa. Nesta série de lições, você seguirá um processo comum de desenvolvimento com agentes: começará por uma issue, criará um recurso, verificará o código, validará seu comportamento e, por fim, fará o merge.

> [!NOTE]
> Você usará a mesma conversa e branch durante o fluxo de trabalho do recurso. Normalmente, haveria branches ou pull requests diferentes para cada tipo de arquivo, mas este workshop reúne o trabalho para que você se concentre nos conceitos principais.

Nesta lição, você vai:

- iniciar uma conversa do Copilot com base em uma issue do GitHub.
- definir requisitos no modo Plan.
- implementar o recurso no modo Autopilot.
- revisar o código.
- validar manualmente o recurso no navegador encaminhado.

Nas próximas lições, você atualizará as instruções do repositório, personalizará a skill `quality-checks`, adicionará validação MCP, criará um agente de QA e abrirá o PR do recurso.

## Cenário

O catálogo da Tailspin Toys está crescendo e as pessoas precisam filtrar jogos por categoria e publicadora. A issue do backlog descreve o recurso, mas ainda é necessário concordar em detalhes, como combinar filtros. Você usará o modo Plan para tomar essas decisões e, depois, autorizará uma implementação com escopo definido pelo Autopilot.

## Contexto

Adicionar agentes de programação de IA ao fluxo de trabalho não muda os fundamentos do desenvolvimento; na verdade, eles ficam ainda mais importantes. Um fluxo comum:

1. Comece por uma issue que descreva o trabalho.
2. Planeje o que será criado.
3. Implemente e revise o código.
4. Execute testes para validar o código.
5. Valide manualmente a nova funcionalidade.
6. Crie um pull request (PR).
7. Depois da revisão do código e da aprovação da integração contínua, faça merge.

> [!NOTE]
> O fluxo exato varia conforme a equipe e a organização, mas a maioria segue uma abordagem semelhante.

Esse processo ajuda a garantir que o código gerado por IA cumpra os requisitos e passe pelas mesmas verificações que o código escrito manualmente.

## Modos de conversa

O **modo de conversa** controla o nível de autonomia do agente. Pressione <kbd>Shift</kbd>+<kbd>Tab</kbd> para alternar:

- **Interactive:** você trabalha com o agente. Ele sugere alterações e aguarda sua orientação antes de continuar.
- **Plan:** o agente cria um plano e não pode editar arquivos do projeto.
- **Autopilot:** o agente trabalha de forma autônoma: escreve código, executa testes e itera até concluir a tarefa.

Comece no modo Plan, revise o plano e depois use Autopilot para implementá-lo.

## Comece pela issue

Antes de iniciar o trabalho de filtragem, volte ao Codespace e prepare o repositório e o terminal.

1. Volte ao Codespace e reinicie-o se estiver parado.
2. Confirme que o PR das avaliações por estrelas foi integrado.
3. Se o terminal não estiver aberto, pressione <kbd>Control</kbd>+<kbd>`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux).
4. Atualize `main` e crie uma branch para a filtragem:

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Inicie o Copilot CLI:

   ```bash
   copilot --yolo
   ```

6. Pressione <kbd>Tab</kbd> duas vezes para abrir a guia **Issues**.
7. Pressione <kbd>A</kbd> para exibir todas as issues.
8. Use as setas para selecionar a issue **Allow users to filter games by category and publisher**.
9. Pressione <kbd>C</kbd> para adicionar a issue ao prompt e voltar à guia **Session**.

O prompt começará com `#7` (ou outro número). O caractere `#` adiciona o contexto da issue ou do pull request do GitHub.

## Planeje o recurso de filtragem

Planejar permite definir a abordagem antes de implementar um recurso. Para tarefas complexas, vale reservar um tempo para o planejamento.

1. Pressione <kbd>Shift</kbd>+<kbd>Tab</kbd> para mudar para o modo Plan. Confirme que o indicador abaixo do prompt mostra **Plan**.
2. Depois da referência à issue, digite:

   ```plaintext
   Create a plan for implementing this feature.
   ```

O Copilot explorará o projeto e determinará a melhor abordagem.

3. Responda às perguntas do Copilot sobre como os filtros devem funcionar. Escolha as opções que melhor atendem aos seus requisitos.
4. Quando o plano estiver pronto, pressione <kbd>Control</kbd>+<kbd>E</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) para expandi-lo.
5. Leia o plano e peça que o Copilot revise qualquer parte que não corresponda às suas decisões.

## Autorize o Autopilot

Depois de revisar o plano, implemente-o com o modo Autopilot.

1. Selecione **Accept plan and build on autopilot (recommended)** ou uma opção com nome semelhante na versão instalada.
2. Confirme que o indicador do modo mostra **Autopilot**.
3. Acompanhe o Copilot implementar o plano, gerar código e executar testes.

> [!NOTE]
> A aprovação pode iniciar a implementação imediatamente; revise o plano antes. Se o Copilot informar que faltam dependências ou que há conflito de portas, resolva o problema de configuração antes de considerar as verificações concluídas.

## Revise e verifique a implementação

Como qualquer código, o código gerado precisa ser revisado antes do merge.

1. Pressione <kbd>Shift</kbd>+<kbd>Tab</kbd> para mudar para Interactive. Confirme que o indicador não mostra **Plan** nem **Autopilot**.
2. Digite `/diff` e inspecione a implementação da filtragem e os testes.
3. Compare o resultado com a issue e as decisões de planejamento.
4. Depois da revisão, pressione <kbd>Esc</kbd> para sair da exibição de diff.
5. Revise os resultados das verificações do projeto e peça ao Copilot para corrigir eventuais falhas.

## Explore a nova funcionalidade

Vamos iniciar o aplicativo e abrir o site pela porta encaminhada do Codespaces.

1. Peça ao Copilot para iniciar o aplicativo:

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Quando o Codespaces indicar que a porta `4321` está disponível, selecione **Open in Browser**.
3. Teste os filtros de categoria e publicadora e as combinações definidas no plano.
4. Confirme se o reset e os resultados vazios correspondem à issue e às suas decisões.
5. Volte ao Codespace e peça ao Copilot para parar o servidor que iniciou.

## Resumo e próximos passos

Você usou diferentes modos de conversa para criar e revisar um recurso. Nesta lição, você:

- iniciou uma conversa do Copilot com base em uma issue do GitHub.
- definiu requisitos no modo Plan.
- implementou o recurso no modo Autopilot.
- revisou o código.
- validou manualmente o recurso no navegador encaminhado.

Na próxima lição, você verá como o código é gerado e como seguir as práticas documentadas ao [usar instruções personalizadas][next-lesson].

## Recursos

- [Autopilot no GitHub Copilot CLI][autopilot]
- [Referência de comandos do Copilot CLI][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
