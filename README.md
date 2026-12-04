# ovlSysmodules для Ryazhahand

`ovlSysmodules` — overlay-меню для Nintendo Switch, которое показывает установленные sysmodule и позволяет включать, выключать и настраивать их автозапуск без выхода из игры.

Проект основан на актуальном исходнике `ppkantorski/ovl-sysmodules`, но использует библиотеку [`libryazhahand`](https://github.com/Dimasick-git/libryazhahand-deko). Все пользовательские строки интерфейса переведены на русский язык. Русские формулировки не длиннее соответствующих исходных английских строк более чем на три видимых символа; это автоматически проверяется перед сборкой.

## 1.5.4

Обновлена libryazhahand. Компактный текст и элементы в оверлее. libnx 4.12.0.

## Установка

Скачайте файл `ovlSysmodules.zip` из раздела релизов и распакуйте его в корень SD-карты. В архив уже включены следующие пути:

| Содержимое | Путь на SD-карте |
| --- | --- |
| Overlay | `/switch/.overlays/ovlSysmodules.ovl` |
| Русские строки | `/config/ryazhahand/ovlSysmodules/lang/ru.json` |

## Сборка

Перед локальной сборкой инициализируйте подмодуль, затем выполните `make`:

```sh
git submodule update --init --recursive
make -j"$(nproc)"
```

Готовый файл будет создан как `ovlSysmodules.ovl`. Последние четыре байта файла имеют сигнатуру `RYZH`; журнал сборки выводит строку `Ryazhahand signature has been added.`

## Releases

Pushes build the overlay. Releases are published only for version tags and contain ovlSysmodules.zip.

## Проверка локализации

```sh
python3 scripts/check_translation_lengths.py
```

Команда проверяет, что каждая отображаемая русская строка не превышает длину исходной английской строки более чем на три символа. Служебные значки шрифта Nintendo Switch в расчёт не входят.

<!--RYAZHENKA-ECOSYSTEM-->

## 🥛 Экосистема Ryazhenka

[![Ryazhenka CFW](https://img.shields.io/badge/Ryazhenka-CFW-c55a2b?style=for-the-badge&logo=nintendoswitch&logoColor=white)](https://github.com/Dimasick-git/Ryzhenka)
[![экосистема все проекты](https://img.shields.io/badge/%D1%8D%D0%BA%D0%BE%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D0%B0-%D0%B2%D1%81%D0%B5%20%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D1%8B-3e6b48?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Dimasick-git/Ryzhenka#-экосистема)
[![Telegram сообщество](https://img.shields.io/badge/Telegram-%D1%81%D0%BE%D0%BE%D0%B1%D1%89%D0%B5%D1%81%D1%82%D0%B2%D0%BE-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/Ryazhenkacfw)

**ovlSysmodules** — часть **Ryazhenka CFW**, раздел «🧩 Оверлеи и библиотека».

- **Использует:** [libryazhahand-deko](https://github.com/Dimasick-git/libryazhahand-deko).
- **Используется в:** [Ryazhenka](https://github.com/Dimasick-git/Ryzhenka).
- Карта связей и все проекты — в [хабе Ryzhenka](https://github.com/Dimasick-git/Ryzhenka#-экосистема).

EN: part of the [Ryazhenka CFW](https://github.com/Dimasick-git/Ryzhenka) ecosystem for Nintendo Switch.

<!--/RYAZHENKA-ECOSYSTEM-->
