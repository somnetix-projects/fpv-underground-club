# FPV Underground Club

**by Somnetix FPV · Eesti**

Реалистичный FPV-симулятор в браузере с настоящим Betaflight внутри. Две локации, построенные по видео и фото реальных мест:

- Заброшенная радиостанция Лайтсе
- Заброшенный институт Локса

*A realistic in-browser FPV drone simulator running real Betaflight firmware, set in two abandoned places in Estonia.*

## Как играть

Открой страницу игры по ссылке в разделе About справа. Нужен компьютер, Chrome или Edge.

Без интернета: Code → Download ZIP, распакуй и открой `index.html`. Файл `laitse.js` должен лежать рядом.

**Пульт:** подключи по USB, выбери на нём «USB Joystick» и пошевели стиком. Затем «Настройки» → «Пульт». Подойдёт и геймпад.

**Клавиши:** Esc — пауза, R — на старт, G — перевернуть дрон, C — вид, F8 — Betaflight Configurator, F11 — на весь экран.

## Что внутри

- Betaflight 2025.12 и Betaflight Configurator, перенос настроек своего дрона через diff
- свой дрон из деталей: моторы, пропеллеры, вес, батарея
- редактор трасс, таймер, рекорды и призрак
- автояркость камеры, помехи видео, ветер, поломки

Трассы, дроны и настройки хранятся только в браузере игрока.

## Лицензия и авторы

Код распространяется по GPL-3.0 (файл [LICENSE](LICENSE)), без гарантий. Исходники и сборка описаны в [src/README.md](src/README.md).

Игра использует [Betaflight](https://github.com/betaflight/betaflight), [Betaflight Configurator](https://github.com/betaflight/betaflight-configurator), [libfpv](https://github.com/hammerill/libfpv), [SimITL](https://github.com/AJ92/SimITL), [LarpFPV](https://github.com/Printathan/LarpFPV), three.js (MIT), шрифты Dela Gothic One и Rubik (OFL 1.1).

Название, картинка меню, фотографии и фототекстуры не входят в лицензию на код. Права на них остаются у их авторов.

Это любительский проект, он не связан с командой Betaflight. Игра не приглашает посещать эти здания: они аварийные, и вход туда может быть запрещён.
