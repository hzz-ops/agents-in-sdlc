---
title: "Exercício 2 - Adicionar funcionalidade com o Agent Mode do Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Até mesmo uma atualização simples costuma envolver vários arquivos e tarefas, como executar testes. Uma pessoa desenvolvedora precisa localizar os arquivos, fazer alterações, executar testes, depurar e descobrir o que faltou. O Agent Mode do Copilot pode explorar a estrutura do projeto, fazer alterações coordenadas, executar tarefas e corrigir problemas.

> [!NOTE]
> Embora tenham nomes semelhantes, o modo de agente e o agente de nuvem oferecem experiências diferentes. O modo de agente trabalha no IDE, com ciclos rápidos de feedback e interação. O agente de nuvem trabalha de forma assíncrona, como uma pessoa da equipe, interagindo por meio de issues e pull requests.

Neste exercício, você aprenderá como o Agent Mode:

- explora o projeto, identifica arquivos relevantes e coordena alterações;
- implementa recursos na interface e na camada de dados;
- gera alterações e testes que você deve revisar antes do merge.

## Cenário

À medida que a lista de jogos cresce, você quer permitir que as pessoas filtrem por categoria e editora. No exercício anterior, você adicionou um auxiliar de editoras. Agora, conclua o trabalho restante na camada de dados, na interface e nos testes usando o Agent Mode do Copilot.

## Execute o site Tailspin Toys

Antes de alterar qualquer coisa, explore o site para entender sua funcionalidade atual. O site de financiamento coletivo para jogos de tabuleiro com tema de desenvolvimento é um único aplicativo Astro, que gera HTML estático durante o build. As páginas consultam um banco SQLite local pelo Drizzle ORM; não há API de back-end separada nem framework de interface no cliente. Os auxiliares reutilizáveis de acesso a dados ficam em `src/lib/`, e a interatividade usa um elemento `<script>` do Astro, com escopo limitado e APIs padrão do DOM.

### Inicie o site

O comando `npm run dev` inicia o servidor de desenvolvimento Astro.

1. Volte ao Codespace. Você deve estar na branch `main` depois do exercício anterior.
2. Abra um terminal com <kbd>Control</kbd>+<kbd>`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux).
3. Crie uma branch para o trabalho de filtragem:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Inicie o site:

   ```bash
   npm run dev
   ```

   Quando o servidor Astro estiver pronto, você verá uma mensagem com a URL, semelhante a:

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> Se uma caixa de diálogo solicitar que você abra `http://localhost:4321` em um navegador, feche-a selecionando **x**.

5. Mantenha <kbd>Command</kbd> (Mac) ou <kbd>Ctrl</kbd> (Windows/Linux) pressionada e selecione o endereço `http://localhost:4321` no terminal.

> [!NOTE]
> Em um Codespace, selecionar o link local no terminal redireciona para `https://<your-codespace-name>-4321.app.github.dev/`, um túnel privado para o servidor do Codespace.

### Explore o site

- **Página inicial**: mostra uma lista de jogos de tabuleiro com títulos, imagens e descrições.
- **Página de detalhes do jogo**: ao selecionar um jogo, você verá o título, a descrição, a editora e a categoria, entre outras informações.

## Explore o backlog com o Copilot

> [!TIP]
> **Abra o Copilot Chat**
>
> No Codespace, abra o painel Copilot Chat e selecione **New Chat** para iniciar uma conversa limpa. O modo e o modelo variam por exercício; cada etapa informa o que selecionar.

O site já funciona, mas vamos adicionar recursos. O modelo do projeto cria automaticamente um backlog de issues. Peça ao GitHub Copilot para exibi-lo:

1. Selecione **Agent** na lista de agentes da visualização Chat. O agente planeja e implementa alterações em vários arquivos, executa comandos e ferramentas.

   ![Captura de tela mostrando o seletor de agentes na visualização Chat.](../../../_images/shared-chat-mode-selector.png)
2. Selecione **Claude Sonnet 4.5** na lista de modelos.

> [!CAUTION]
> Os autores não estão recomendando um modelo específico. Este workshop foi criado com Claude Sonnet 4.5 para que as sugestões fossem relativamente consistentes. Como os LLMs são probabilísticos, as sugestões podem variar; isso é normal.

> [!NOTE]
> Devido à natureza probabilística dos LLMs, o Copilot pode usar um comando MCP diferente, mas ainda deverá concluir a tarefa.

3. Envie este prompt:

   ```plaintext
   Mostre o backlog de itens do meu repositório do GitHub. Ajude-me a priorizá-los de acordo com o que será mais útil para as pessoas usuárias.
   ```

4. Selecione **Continue** para executar o comando que lista as issues.
5. Revise a lista e a priorização sugerida.

## Revise os arquivos de instruções

Antes de pedir ao agente que gere código, revise o arquivo de instruções que fornecerá contexto. O arquivo [de interface do usuário (UI)](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md) explica como adicionar funcionalidades ao site.

1. No Codespace, abra `.github/instructions/ui.instructions.md`.
2. Observe as orientações gerais, que incluem:
   - uma visão geral da arquitetura;
   - princípios para design de componentes, testabilidade e acessibilidade;
   - links para instruções sobre Astro, Tailwind CSS e Drizzle.

> [!TIP]
> Os arquivos de instruções podem referenciar outros arquivos de instruções e arquivos do projeto. Os caminhos são relativos ao arquivo de instruções, o que permite reutilizar conteúdo, dividir instruções complexas e fornecer exemplos e modelos.

## Implemente a filtragem

Para concluir a filtragem, você precisará fazer pelo menos três alterações:

- adicionar ou aprimorar a lógica de filtragem na camada de dados (`src/lib/`);
- adicionar ou atualizar testes do comportamento de filtragem;
- atualizar a página de listagem de jogos com a interface de filtragem.

Os testes também precisam passar antes do merge. O Agent Mode do Copilot pode executar essas tarefas.

1. Continue a conversa atual ou selecione **New Chat**.
2. Selecione **Add Context**, **Instructions** e **ui** como arquivo de instruções.

   ![Captura de tela mostrando a seleção do arquivo de instruções de interface do usuário.](../../../_images/ex3-select-instructions-file.png)
3. Confirme que **Agent** continua selecionado.

   ![Captura de tela mostrando o seletor de agentes na visualização Chat.](../../../_images/shared-chat-mode-selector.png)
4. Confirme que **Claude Sonnet 4.5** continua selecionado.
5. Use este prompt:

   ```plaintext
   Atualize o site para incluir a filtragem por editora e categoria de acordo com os requisitos da issue relacionada no backlog. Um auxiliar de editoras já existe por causa do exercício anterior; preserve e refine esse trabalho conforme necessário enquanto conclui as alterações restantes na camada de dados, na interface e nos testes. Garanta que todos os testes passem antes de concluir. O servidor já está em execução, então não é necessário iniciá-lo.
   ```

6. Observe o Copilot explorar o projeto, localizar auxiliares de dados, interface e testes, alterar os arquivos e executar testes.

   ![Captura de tela mostrando o Copilot explorando os arquivos do projeto](../../../_images/ex3-agent-mode-explores.png)

7. Se solicitado, selecione **Continue** para executar os testes.

   ![Captura de tela mostrando uma caixa de diálogo no painel Copilot Chat que pede confirmação para executar testes](../../../_images/ex3-agent-mode-run-tests.png)
8. Pode haver pausas e falhas nos testes durante o processo. O Copilot alternará entre a geração de código e os testes até concluir a tarefa e não detectar erros.

   ![Captura de tela mostrando uma sessão completa do Copilot Agent Mode](../../../_images/ex3-agent-mode-proposed-changes.png)
9. Examine o código gerado para identificar possíveis problemas.

> [!CAUTION]
> Revise sempre o código gerado pelo Copilot ou por qualquer outra ferramenta de IA.

10. Volte ao navegador com o site em execução e experimente a nova funcionalidade.
11. Depois de confirmar que funciona e revisar o código, selecione **Keep** na janela do Copilot Chat.

## Resumo e próximos passos

Você usou o Agent Mode do GitHub Copilot para adicionar recursos ao site Tailspin Toys. Você aprendeu como:

- implementar recursos na interface e na camada de dados;
- explorar o projeto, identificar arquivos relevantes e coordenar alterações;
- revisar alterações e testes gerados antes do merge.

Agora, vamos [testar o recurso com o servidor MCP do Playwright][next-lesson] e abrir um pull request.

### Exercício extra — implemente paginação

À medida que a lista de jogos cresce, será necessário implementar paginação. Use as habilidades deste exercício e peça ao Copilot que atualize o site. Considere se a pessoa usuária poderá escolher o tamanho da página ou se ele será fixo; forneça as orientações necessárias e itere sobre o resultado.

## Recursos

- [Modos ask, edit e agent do Copilot: o que fazem e quando usar cada um][choose-mode]
- [Modo de agente no VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
