---
title: "RPG Migrate: Running Windows RPG Maker Games on macOS and Linux"
description: "I built a small npm tool that packages RPG Maker MV and MZ games for macOS and Linux."
featuredImage: "/content/posts/rpgmigrate/main.png"
featuredImageAlt: "RPG Migrate icon"
date: 2026-12-08
tags:
  - node
  - npm
  - games
locale: en
translationKey: rpgmigrate
---

> Try [rpgmigrate on npm](https://www.npmjs.com/package/rpgmigrate) or check out the [source on GitHub](https://github.com/Dihgg/rpgmigrate).

## Another game, another compatibility problem

In my post about [Electron Archshift](../electron-archshift/), I wrote about getting a game built for **Apple Silicon** to run on my **Intel** Mac. This time, I opened a game folder and spotted an old acquaintance, a Windows `.exe`.

![Oh crap, here we go again](https://media.giphy.com/media/a8n1UNTJXoLz01dpg0/giphy.gif)

I could reach for [**Wine**](https://www.winehq.org) or [**CrossOver**](https://www.codeweavers.com). But the game was made with [**RPG Maker**](https://rpgmakerweb.com) (**MV** or **MZ**), and those games often ship some interesting files alongside the executable, including an `index.html`, **JavaScript**, and other game files. Sometimes it all lives in a `www/` folder. That got me wondering.

> 🤔 Could I use those files to open the game in a **macOS** window?

## A new home for the same game

These **RPG Maker** exports typically use [**NW.js**](https://nwjs.io) to run web code in a desktop window, much like [**Electron**](https://www.electronjs.org). I figured I could build a little app that loads the game and provides some of the **NW.js** functions it expects. And it worked!

Once that worked, I had the usual programmer thought.

> 🤔 Could I automate this?

That's how **[RPG Migrate](https://github.com/Dihgg/rpgmigrate)** was born!

---

## How do I use it?

On **macOS** or **Linux**, with [**Node.js**](https://nodejs.org/en) installed, point it at the extracted game folder.

```bash
npx rpgmigrate "/path/to/game"
```

By default, it targets your current operating system and native architecture and writes the result to `./dist`. The first build downloads the matching **Electron** runtime. Later builds can reuse it from the cache.

On **macOS**, you get a `.app`. On **Linux**, you get a folder with the executable inside.

You can also specify the **platform** and **architecture**.

```bash
# Run this on macOS to build an app for Intel Macs.
npx rpgmigrate "/path/to/game" --platform darwin --arch x64
```

### One thing to watch for

Some games rely on native plugins or **NW.js** functions the app doesn't provide. Those games may need a few tweaks. But if yours is compatible, you can run a **Windows RPG Maker** game right on your **Mac** or **Linux** machine! 👀
