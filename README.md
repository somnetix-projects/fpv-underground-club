# FPV Underground Club

**by Somnetix FPV · Eesti**

### ▶ [Play in your browser](https://somnetix-projects.github.io/fpv-underground-club/)

[English](#english) · [Русский](#русский)

## English

A realistic FPV drone simulator that runs in the browser with real Betaflight firmware inside. Five locations, rebuilt from videos and photos of real places in Estonia:

- Abandoned radio station, Laitse
- Abandoned institute, Loksa
- Al Mare business centre, Tallinn
- Abandoned warehouse, Kohila
- Tallinn TV Tower, full height, 314 m

### How to play

Open the [game page](https://somnetix-projects.github.io/fpv-underground-club/). You need a computer with Chrome or Edge. The game menus are in Russian, Betaflight Configurator is in English.

Offline: Code → Download ZIP, unpack it and open `index.html`. Keep `laitse.js`, `almare.js`, `kohila.js` and `teletorn.js` next to it.

**Radio:** connect it by USB, choose "USB Joystick" on the radio and move a stick. Then open «Настройки» (Settings) → «Пульт» (Radio). A gamepad works too.

**Keys:** Esc: pause, R: back to start, G: flip the drone over, C: change view, M: music on or off, F8: Betaflight Configurator, F9: performance diagnostics, F11: full screen.

### What's inside

- Betaflight 2025.12 with Betaflight Configurator; bring over your own drone's settings with a diff
- build your own drone from parts: motors, propellers, weight, battery
- fly with friends: open «Мультиплеер» (Multiplayer), create a room and send the link; up to 8 pilots, no drone-to-drone collisions
- your own maps: open a `.fpvmap` file, or make one with an AI assistant and the [FPV Map Kit](https://github.com/somnetix-projects/fpv-map-kit)
- track editor, lap timer, records and a ghost of your best run
- camera auto exposure, video noise, wind, damage
- original phonk and drum & bass music, computed by code while you fly; no audio files

Tracks, drones, own maps and settings are stored only in the player's browser. Tracks and drones can be saved to a file and shared. In a shared room your name, drone and position go through a relay server to the other pilots; the server does not store them.

### License and credits

The code is released under GPL-3.0 (see [LICENSE](LICENSE)), with no warranty. Sources and build steps are described in [src/README.md](src/README.md) (in Russian).

The game uses [Betaflight](https://github.com/betaflight/betaflight), [Betaflight Configurator](https://github.com/betaflight/betaflight-configurator), [libfpv](https://github.com/hammerill/libfpv), [SimITL](https://github.com/AJ92/SimITL), [LarpFPV](https://github.com/Printathan/LarpFPV), three.js (MIT), a cowbell recipe from [Phonk Drift Studio](https://github.com/pi0trdotsys/phonk-drift-studio) (MIT, © 2026 Piotr Rosiński), and the fonts Dela Gothic One and Rubik (OFL 1.1).

The name, menu picture, photos and photo textures are not covered by the code license. Their rights stay with their authors.

This is a hobby project and is not affiliated with the Betaflight team. The game is not an invitation to visit the abandoned buildings: they are unsafe, and entry may be prohibited. The Al Mare tower is an unofficial recreation: the project is not affiliated with its owners or tenants.

---

## Русский

Реалистичный FPV-симулятор в браузере с настоящим Betaflight внутри. Пять локаций, построенных по видео и фото реальных мест:

- Заброшенная радиостанция Лайтсе
- Заброшенный институт Локса
- Бизнес-центр Al Mare, Таллинн
- Заброшенный склад Кохила
- Таллиннская телебашня в полный рост, 314 м

### Как играть

Открой [страницу игры](https://somnetix-projects.github.io/fpv-underground-club/). Нужен компьютер, Chrome или Edge.

Без интернета: Code → Download ZIP, распакуй и открой `index.html`. Файлы `laitse.js`, `almare.js`, `kohila.js` и `teletorn.js` должны лежать рядом.

**Пульт:** подключи по USB, выбери на нём «USB Joystick» и пошевели стиком. Затем «Настройки» → «Пульт». Подойдёт и геймпад.

**Клавиши:** Esc — пауза, R — на старт, G — перевернуть дрон, C — вид, M — музыка, F8 — Betaflight Configurator, F9 — диагностика FPS, F11 — на весь экран.

### Что внутри

- Betaflight 2025.12 и Betaflight Configurator, перенос настроек своего дрона через diff
- свой дрон из деталей: моторы, пропеллеры, вес, батарея
- полёт с друзьями: «Мультиплеер» → «Создать комнату», отправь ссылку; до 8 пилотов, дроны друг с другом не сталкиваются
- свои карты: открой файл `.fpvmap` или сделай карту с помощью ИИ и набора [FPV Map Kit](https://github.com/somnetix-projects/fpv-map-kit)
- редактор трасс, таймер, рекорды и призрак
- автояркость камеры, помехи видео, ветер, поломки
- своя музыка, фонк и драм-н-бейс: её считает код во время полёта, звуковых файлов нет

Трассы, дроны, свои карты и настройки хранятся только в браузере игрока. Трассы и дроны можно сохранить в файл и отправить другу. В общей комнате имя, дрон и его положение идут другим пилотам через сервер, сервер их не хранит.

### Лицензия и авторы

Код распространяется по GPL-3.0 (файл [LICENSE](LICENSE)), без гарантий. Исходники и сборка описаны в [src/README.md](src/README.md).

Игра использует [Betaflight](https://github.com/betaflight/betaflight), [Betaflight Configurator](https://github.com/betaflight/betaflight-configurator), [libfpv](https://github.com/hammerill/libfpv), [SimITL](https://github.com/AJ92/SimITL), [LarpFPV](https://github.com/Printathan/LarpFPV), three.js (MIT), рецепт каубелла из [Phonk Drift Studio](https://github.com/pi0trdotsys/phonk-drift-studio) (MIT, © 2026 Piotr Rosiński), шрифты Dela Gothic One и Rubik (OFL 1.1).

Название, картинка меню, фотографии и фототекстуры не входят в лицензию на код. Права на них остаются у их авторов.

Это любительский проект, он не связан с командой Betaflight. Игра не приглашает посещать заброшенные здания: они аварийные, и вход туда может быть запрещён. Башня Al Mare воссоздана неофициально: проект не связан с её владельцами и арендаторами.
