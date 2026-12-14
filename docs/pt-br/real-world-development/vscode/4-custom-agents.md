---
title: "Exercício 4 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## O que são agentes personalizados?

Os [agentes personalizados][custom-agents-concept] do GitHub Copilot permitem criar assistentes de IA especializados, voltados a tarefas ou domínios específicos do seu fluxo de desenvolvimento. Ao definir agentes em arquivos Markdown na pasta `.github/agents` do repositório, você fornece ao Copilot instruções focadas, boas práticas, padrões de código e conhecimento específico do domínio, que o orientam a executar determinados tipos de trabalho com mais eficiência. As equipes podem transformar sua expertise em agentes reutilizáveis — um agente de acessibilidade que garante a conformidade com as [WCAG][wcag], um agente de segurança que segue práticas de programação segura ou um agente de testes que mantém padrões de teste consistentes.

Os agentes personalizados são definidos por arquivos Markdown na pasta `.github/agents` do projeto ou, de forma global, em `~/.copilot/agents`. Cada arquivo tem um frontmatter YAML com pelo menos `name` e `description`, seguido por um prompt em Markdown que define o comportamento, a expertise e as instruções do agente.

### Agentes personalizados em comparação com habilidades de agente

Há uma sobreposição lógica entre os agentes personalizados e as [habilidades de agente][agent-skills-concept]. Ambos são definidos principalmente por arquivos Markdown e dizem a uma IA como executar operações. A maneira mais clara de diferenciá-los: um **agente personalizado** é o executor, e as **habilidades** são ferramentas.

Os agentes personalizados têm sua própria janela de contexto e foram criados para orquestrar habilidades (e até outros agentes) ao realizar seu trabalho. Neste laboratório, o agente personalizado de acessibilidade revisa e atualiza o site de acordo com as diretrizes de acessibilidade; durante esse trabalho, ele poderia chamar habilidades como uma de fluxo de pull request ou uma que executa e gerencia testes.

> [!NOTE]
> Não existe uma única maneira "certa" de criar um agente personalizado. Como em tudo que envolve IA, teste e itere para descobrir o que funciona nos seus ambientes e cenários.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## Cenário

A Tailspin Toys está comprometida em garantir que sua plataforma de financiamento coletivo seja acessível a todos os usuários, independentemente de suas habilidades visuais ou preferências. Comentários recentes dos usuários destacaram que alguns consideram o tema escuro atual difícil de ler, devido ao contraste insuficiente entre o texto e as cores de fundo. Para tratar desse problema de acessibilidade, a equipe de design solicitou a implementação de um modo de alto contraste que os usuários possam ativar e desativar.

Como a acessibilidade é crítica, você quer garantir que isso seja implementado o mais rápido possível. Você usará um agente personalizado para gerar a funcionalidade.

Neste exercício, você vai:

- revisar um agente personalizado de acessibilidade existente.
- usar o agente de acessibilidade no Copilot Chat para implementar um modo de alto contraste.

## Revisar o agente personalizado de acessibilidade

Um agente personalizado de acessibilidade já foi criado para você. Vamos revisar o conteúdo para entender como ele orientará o Copilot.

Volte ao codespace, abra um terminal e mude para uma nova branch criada a partir da `main` para o trabalho de acessibilidade (você manterá o PR de filtragem do Exercício 3 separado):

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. Abra `.github/agents/accessibility.md`.
2. Observe o frontmatter YAML com os campos `name` e `description`.

> [!CAUTION]
> O frontmatter com `name` e `description` é obrigatório para agentes personalizados.

3. Em seguida, percorra e revise as próximas seções, que destacam:
   - As responsabilidades principais ao gerar código para um site acessível.
   - Boas práticas de acessibilidade.
   - Exemplos de código em HTML, CSS e JavaScript.
   - Uma lista de armadilhas e erros comuns.

## Usar o agente personalizado no Copilot Chat

O VS Code exibe todos os agentes personalizados definidos em `.github/agents` na lista suspensa de agentes, na parte inferior da exibição do Copilot Chat. Você pode selecionar um agente personalizado para limitar uma sessão de chat às instruções e ferramentas desse agente.

> [!TIP]
> **Abra o Copilot Chat**
>
> Antes de começar os exercícios abaixo, volte ao codespace, abra o painel do Copilot Chat e selecione **New Chat** para iniciar uma conversa limpa. A seleção de modo e de modelo varia a cada exercício — cada etapa indica onde isso importa.

1. Selecione **Agent** na lista suspensa de agentes da exibição Chat, caso ainda não esteja selecionado.

   ![Captura de tela mostrando o seletor de agentes na exibição Chat.](../../../_images/shared-chat-mode-selector.png)

2. Abra a lista suspensa de agentes na parte inferior da exibição de chat (ela mostra o agente ativo — por padrão, **default**).
3. Selecione **Accessibility agent** na lista de agentes disponíveis.
4. Envie o prompt a seguir ao agente de acessibilidade:

    ```plaintext
    Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
    ```

5. O Copilot Chat começará a trabalhar — ele explorará a base de código, proporá alterações e aplicará edições nos arquivos do projeto. Cada edição aparecerá em linha no chat, com o caminho do arquivo e um diff que você pode revisar.
6. À medida que as edições são aplicadas, o indicador **Files changed** é atualizado para que você veja o conjunto de trabalho que o agente modificou.

> [!NOTE]
> Esse processo provavelmente levará alguns minutos. O Copilot está fazendo alterações reais no seu repositório — ele editará arquivos existentes, como os componentes Astro, o CSS e quaisquer testes relacionados, durante o trabalho.

Você revisará e orientará esse trabalho em andamento no próximo exercício.

## Resumo e próximas etapas

Esta lição explorou os [agentes personalizados][custom-agents] no GitHub Copilot, assistentes de IA especializados voltados a tarefas e domínios específicos. Com eles, você pode transformar a expertise e os padrões da sua equipe em agentes reutilizáveis, que orientam o Copilot a executar determinados tipos de trabalho com mais eficiência.

Você explorou estes conceitos:

- como os agentes personalizados são definidos.
- como usar um agente personalizado no modo de agente do Copilot Chat.

A seguir, você [monitorará e orientará o trabalho do agente][next-lesson] — revisando as alterações conforme elas acontecem e adicionando um alternador de modo claro à mesma sessão.

## Recursos

- [Sobre agentes personalizados][custom-agents]
- [Criar agentes personalizados na sua IDE][creating-custom-agents-ide]
- [Agentes personalizados no VS Code][custom-agents-vscode]
- [Configuração de agentes personalizados][custom-agents-config]
- [Agentes personalizados no awesome-copilot][awesome-copilot-agents]

---

| [← Lição anterior: Testar seu recurso com o servidor MCP do Playwright][previous-lesson] | [Próxima lição: Monitorar e gerenciar agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
