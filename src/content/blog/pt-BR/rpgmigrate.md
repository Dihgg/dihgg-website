---
title: "RPG Migrate: Rodando jogos de RPG Maker no macOS e no Linux"
description: "Criei um pequeno pacote npm para empacotar jogos de RPG Maker MV e MZ para macOS e Linux."
featuredImage: "/content/posts/rpgmigrate/main.png"
featuredImageAlt: "Ícone do RPG Migrate"
date: 2026-12-08
tags:
  - node
  - npm
  - games
locale: pt-BR
translationKey: rpgmigrate
---

> Experimente o [rpgmigrate no npm](https://www.npmjs.com/package/rpgmigrate) ou confira o [código no GitHub](https://github.com/Dihgg/rpgmigrate).

## Outro jogo, outro problema de compatibilidade

No post sobre o [Electron Archshift](../electron-archshift/), contei como fiz um jogo feito para rodar no **Apple Silicon** funcionar no meu Mac **Intel**. Dessa vez, na pasta de um jogo, encontrei outro velho conhecido: um `.exe`.

![Oh crap, here we go again](https://media.giphy.com/media/a8n1UNTJXoLz01dpg0/giphy.gif)

Eu poderia recorrer ao [**Wine**](https://www.winehq.org) ou [**CrossOver**](https://www.codeweavers.com). Mas o jogo era feito com [**RPG Maker**](https://rpgmakerweb.com) (**MV** ou **MZ**) e esses jogos costumam trazer uns arquivos interessantes juntos de seus executáveis: um `index.html`, códigos **JavaScript** e outros arquivos do jogo. Às vezes, tudo isso fica dentro de uma pasta `www/`, vendo isso, me perguntei:

> 🤔 Será que dá para aproveitar esses arquivos e abrir o jogo numa janela do **macOs**? 

## Uma nova casa para o mesmo jogo

Essas exportações do **RPG Maker** normalmente usam [**NW.js**](https://nwjs.io) para rodar código web numa janela, não muito diferente do que faz o [**Electron**](https://www.electronjs.org). Desta forma, pensei que talvez fosse possível criar um pequeno aplicativo que consiguisse carregar o jogo e oferecer algumas das funções do **NW.js**, e isso funcionou!

Com isso funcionando, veio aquela pergunta de programador:

> 🤔 Será que dá para automatizar esse processo?

Foi assim que nasceu o **[RPG Migrate](https://github.com/Dihgg/rpgmigrate)**!

---

## Como usar?

No **macOS** (ou no **Linux**), com [**Node.js**](https://nodejs.org/en), passe o caminho da pasta extraída do jogo:

```bash
npx rpgmigrate "/caminho/do/jogo"
```

Por padrão, ele usa o sistema e a arquitetura nativa da sua máquina e grava o resultado em `./dist`. Na primeira vez, baixa a versão correspondente do **Electron**. Nas próximas, devido a *cache* ele consegue reaproveitar o download.

No **macOS**, o resultado é um `.app`. No Linux, é uma pasta (com o executável dentro).

Você também pode especificar a **plafarma** e **arquitetura**, por exemplo:

```bash
# O código a seguir irá resultar em um .app compatível com macOS Intel
npx rpgmigrate "/caminho/do/jogo" --platform darwin --arch x64
```

### Atenção!
Alguns jogos dependem de plugins nativos ou de funções do **NW.js** que o aplicativo não oferece. Nesses casos, pode ser necessário fazer alguns ajustes. Mas, se o seu jogo for compatível, você vai conseguir rodar jogos de **Windows** que foram feitos em **RPG Maker** nativamente! 👀
