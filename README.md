## Для чего это необходимо?
При активной работе на нескольких рабочих столах (```Win + Tab```, ```Win + Ctrl + Arrow```) бывыет закусывает курсор и он прекращает отображаться. Это приложение можно быстро вызвать, оно вернет курсор на экран, а затем само закроется.

## Как использовать?

- Установи последний релиз: [![GitHub release](https://img.shields.io/github/release/zavarich/cursorSaver?include_prereleases=&sort=semver&color=%237733dd)](https://github.com/zavarich/cursorSaver/releases/)
- Рекомендую для удобства открытия поставить себе [PowerToys](https://apps.microsoft.com/detail/xp89dcgq3k6vld?hl=ru-RU&gl=SE)\
    При помощи ```Alt + Space``` можно быстро открывать ярлыки с рабочего стола

<center>
<img src="людское.ico">
</center>

> [!WARNING]
> Оригинальное приложение сделано сугубо под Windows, на другие OC переноситься оно не будет.

## Как поставить код?

1. Установи [зависимости Tauri](https://v2.tauri.app/start/prerequisites/#windows)
2. Пиши ```npm create tauri-app@latest```
3. Заполняй:
    - cursorSaver
    - ru.zavarich.cursorSaver
    - TypeScript / JavaScript
    - npm
    - Vanilla
    - JavaScript
4. Пиши ```npm install```, затем ```npm run tauri add process```
5. Замени в ```./src-tauri``` следущее: ```./capabilities```, ```./icons```, ```./src/lib.rs```, ```./tauri.conf.json``` на файлы из ```.core```
6. Запускай ```npm run tauri dev```

## Как собрать в .exe?

1. В консоли пиши ```npm run tauri build```
2. Готовые установщики будут лежать в ```.\src-tauri\target\release\bundle```

## Социальные интерактивы

[![Discord - ZavarichRU](https://img.shields.io/badge/Discord-ZavarichRU-5865F2?logo=discord&logoColor=white)](https://discord.gg/ZmBKFjvhZp)
[![YouTube - Zavarich](https://img.shields.io/badge/YouTube-Zavarich-FF0033?logo=youtube&logoColor=white)](https://youtube.com/@ZavarichRU)
[![Twitch - Cuburuka](https://img.shields.io/badge/Twitch-Cuburuka-9146FF?logo=twitch&logoColor=white)](https://twitch.tv/cuburuka)