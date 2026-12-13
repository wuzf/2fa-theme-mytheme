# Temas da comunidade do 2FA

**[Testar temas online](https://2fa-themes.pages.dev/)**

Este repositório público reúne os temas da comunidade do [2FA](https://github.com/wuzf/2fa). Os autores enviam pacotes completos por meio de pull requests (PRs). Depois que a equipe de manutenção analisa e integra o PR, o tema pode ser selecionado diretamente nas versões do 2FA compatíveis com o catálogo da comunidade.

<!-- README_LANGUAGE_NAV_START -->

[English](../../README.md) · [简体中文](../zh-CN/README.md) · [繁體中文](../zh-TW/README.md) · [日本語](../ja/README.md) · [한국어](../ko/README.md) ·
[Deutsch](../de/README.md) · [Français](../fr/README.md) · [Español](../es/README.md) · **[Português (Brasil)](README.md)** · [Italiano](../it/README.md) ·
[Русский](../ru/README.md) · [Türkçe](../tr/README.md) · [Bahasa Indonesia](../id/README.md) · [Tiếng Việt](../vi/README.md) · [ไทย](../th/README.md)

<!-- README_LANGUAGE_NAV_END -->

Os pacotes ficam armazenados neste repositório. O autor pode incluir o endereço do próprio repositório como referência. Se ele excluir ou renomear o repositório, torná-lo privado ou deixar de mantê-lo, os temas já aceitos continuam aqui e os temas instalados não são afetados.

## Como usar um tema

No 2FA, acesse **Configurações → Aparência e temas → Temas → Temas da comunidade**. Escolha um tema, confira a prévia e aplique-o. Os temas estão disponíveis a partir do 2FA 2.0.0. Se você usa uma versão anterior, atualize-a primeiro. Se o catálogo estiver temporariamente indisponível, baixe `themes/<manifest.id>/2fa-theme.zip` e importe o arquivo em **Aparência e temas**.

Você pode importar temas pessoais de um arquivo ou pela URL do seu repositório sem publicá-los no catálogo.

Para criar seu tema, comece pelo modelo [wuzf/2fa-theme-template](https://github.com/wuzf/2fa-theme-template). Os guias [Temas personalizados](https://github.com/wuzf/2fa/blob/main/docs/THEMES.md) e [Temas para toda a interface e SDK](https://github.com/wuzf/2fa/blob/main/docs/THEME_APP_SDK.md) do projeto principal descrevem os formatos e as interfaces. Ambos estão em chinês.

## Envio e atualização de temas

Consulte o [guia de contribuição](../../CONTRIBUTING.md) (em chinês) para ver o passo a passo. Mantenha apenas os arquivos da versão atual de cada tema.

```text
themes/<manifest.id>/
├── 2fa-theme.zip   Pacote completo do tema, pronto para instalar
├── theme.json      Identificador da licença e URL opcional do repositório do autor
└── LICENSE         Texto completo da licença original
```

Para atualizar um tema, substitua o ZIP no mesmo diretório e gere novamente o `catalog.json`. Não adicione diretórios com números de versão, arquivos ZIP antigos, submódulos nem ponteiros do Git LFS. A equipe usa o histórico do Git para revisar as alterações. O catálogo do aplicativo mostra apenas a versão atual.

O gerador obtém do próprio ZIP o nome, o autor, a descrição, a versão, o ID do pacote, o tamanho e o hash SHA-256 registrados no `catalog.json`. O aplicativo baixa os pacotes deste repositório. Ele não acessa o repositório do autor indicado nos metadados nem executa os scripts de compilação do autor no servidor.

## Verificações do repositório

Execute os comandos a seguir com o Node.js 22 ou superior.

```sh
npm ci --ignore-scripts
npm run catalog
npm run check
npm test
```

A integração contínua usa `pull_request_target` para executar o fluxo de trabalho da branch de destino. O validador e as dependências vêm do commit base exato do PR. O fluxo faz o checkout da branch enviada apenas para ler os dados. O validador compara cada arquivo com a árvore confiável do commit base. Um PR comum de tema só pode alterar `themes/**` e `catalog.json`. A verificação falha se o PR adicionar, alterar ou excluir fluxos de trabalho, o validador, testes, manifestos de dependências, documentação ou outros arquivos. Links e diretórios `node_modules` incluídos no envio também são rejeitados. O `.gitignore` da branch enviada não define o escopo da verificação.

O validador também verifica os formatos de arquivo, as listas de recursos, os hashes, a correspondência entre o nome do diretório e o ID do tema, as licenças e a consistência do catálogo. O fluxo de trabalho tem apenas a permissão `contents: read`. Ele não lê segredos, não executa JavaScript nem scripts de instalação da branch enviada, não instala dependências do repositório do autor e não faz o merge automático de PRs. A equipe ainda revisa a funcionalidade, a aparência, as licenças dos recursos de terceiros e o comportamento do tema em tempo de execução.

O código das ferramentas deste repositório usa a licença [MIT](../../LICENSE). Cada tema segue a licença incluída no diretório e no pacote correspondente. Fontes, imagens e outros recursos de terceiros mantêm as licenças originais.
