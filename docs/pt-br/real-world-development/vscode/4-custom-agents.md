---
title: "Exercício 4 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## O que são agentes personalizados?

Os [agentes personalizados][custom-agents-concept] do GitHub Copilot permitem criar assistentes de IA especializados para tarefas ou domínios específicos do fluxo de desenvolvimento. Arquivos Markdown na pasta `.github/agents` podem fornecer instruções, práticas recomendadas, padrões de código e conhecimento do domínio. As equipes podem transformar sua experiência em agentes reutilizáveis, como um agente de acessibilidade que aplica as diretrizes [WCAG][wcag], um agente de segurança ou um agente de testes.

Os agentes são definidos por arquivos Markdown em `.github/agents` no projeto ou globalmente em `~/.copilot/agents`. Cada arquivo tem frontmatter YAML com pelo menos `name` e `description`, seguido de um prompt Markdown que define o comportamento, a especialidade e as instruções do agente.

### Agentes personalizados e skills de agente

Agentes personalizados e [skills de agente][agent-skills-concept] são definidos principalmente em arquivos Markdown. A distinção mais simples é: o **agente personalizado** é quem executa o trabalho; as **skills** são as ferramentas. O agente tem sua própria janela de contexto e pode coordenar skills ou outros agentes. Neste laboratório, o agente de acessibilidade revisará e atualizará o site conforme as diretrizes, podendo chamar skills para fluxos de pull request ou para executar testes.

> [!NOTE]
> Não há uma única maneira certa de criar um agente. Teste e itere para encontrar o que funciona em seu ambiente e cenário.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## Cenário

A Tailspin Toys quer tornar sua plataforma de financiamento coletivo acessível a todas as pessoas, independentemente da visão ou das preferências visuais. Comentários de usuários indicam que algumas pessoas têm dificuldade para ler o tema escuro por causa do contraste insuficiente entre texto e fundo. A equipe de design solicitou um modo de alto contraste que possa ser ativado e desativado.

Você usará um agente personalizado para implementar rapidamente essa funcionalidade. Neste exercício, revisará um agente de acessibilidade existente e o usará no Copilot Chat.

## Revise o agente personalizado de acessibilidade

O agente de acessibilidade já foi criado.

1. Volte ao Codespace e abra um terminal. Crie uma branch a partir de `main` para manter o trabalho de acessibilidade separado do PR de filtragem do Exercício 3:

   ```bash
   git checkout main
   git pull
   git checkout -b accessibility-vscode
   ```

2. Abra `.github/agents/accessibility.md` e observe os campos `name` e `description` no frontmatter YAML.

> [!CAUTION]
> O frontmatter com `name` e `description` é obrigatório para agentes personalizados.

3. Examine as responsabilidades, as práticas recomendadas de acessibilidade, os exemplos de HTML, CSS e JavaScript e os erros comuns.

## Use o agente personalizado no Copilot Chat

O VS Code mostra os agentes personalizados definidos em `.github/agents` na lista de agentes na parte inferior do Copilot Chat. Você pode selecionar um agente para aplicar as instruções e ferramentas dele à sessão.

> [!TIP]
> **Abra o Copilot Chat**
>
> No Codespace, abra o Copilot Chat e selecione **New Chat** para iniciar uma conversa limpa. O modo e o modelo variam por exercício.

1. Selecione **Agent** na lista de agentes, caso ainda não esteja selecionado.
2. Abra a lista de agentes na parte inferior da visualização Chat.
3. Selecione **Accessibility agent**.
4. Envie este prompt:

   ```plaintext
   Adicione ao site um modo de alto contraste. Deve haver um controle para ativar ou desativar o alto contraste, e a preferência deve persistir após recarregar a página, usando o armazenamento local do navegador.
   ```

5. O Copilot Chat explorará a base de código, proporá alterações e editará os arquivos do projeto. Cada edição aparecerá na conversa com o caminho e um diff para revisão.
6. O indicador **Files changed** será atualizado conforme o agente modificar arquivos.

> [!NOTE]
> O processo pode levar alguns minutos. O Copilot altera arquivos reais do repositório, como componentes Astro, CSS e testes relacionados.

Você revisará e orientará o trabalho na próxima lição.

## Resumo e próximos passos

Esta lição apresentou os [agentes personalizados][custom-agents], assistentes especializados do GitHub Copilot para tarefas e domínios específicos. Você pode transformar a experiência e os padrões da equipe em agentes reutilizáveis. Nesta lição, você examinou como agentes personalizados são definidos e usou um no modo de agente do Copilot Chat.

Em seguida, você vai [monitorar e orientar o trabalho do agente][next-lesson], revisar as alterações durante a execução e adicionar um controle do modo claro à mesma sessão.

## Recursos

- [Sobre agentes personalizados][custom-agents]
- [Criar agentes personalizados no IDE][creating-custom-agents-ide]
- [Agentes personalizados no VS Code][custom-agents-vscode]
- [Configuração de agentes personalizados][custom-agents-config]
- [Agentes personalizados no awesome-copilot][awesome-copilot-agents]

---

| [← Lição anterior: Testar o recurso com o servidor MCP do Playwright][previous-lesson] | [Próxima lição: Monitorar e gerenciar agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
