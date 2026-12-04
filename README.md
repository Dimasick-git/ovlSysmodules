# ovlSysmodules для Ryazhahand

`ovlSysmodules` — оверлей Tesla для Nintendo Switch, который показывает sysmodule из Atmosphère и позволяет управлять их запуском и автозапуском. Интерфейс переведён на русский язык. Проект основан на [ppkantorski/ovl-sysmodules](https://github.com/ppkantorski/ovl-sysmodules) и использует библиотеку [libryazhahand-deko](https://github.com/Dimasick-git/libryazhahand-deko).

## Установка

Скачайте [`ovlSysmodules.zip` из последнего выпуска](https://github.com/Dimasick-git/ovlSysmodules/releases/latest) и распакуйте архив в корень SD-карты. Архив содержит:

| Содержимое | Путь на SD-карте |
| --- | --- |
| Оверлей | `/switch/.overlays/ovlSysmodules.ovl` |
| Русские строки | `/config/ryazhahand/ovlSysmodules/lang/ru.json` |

Для переключения состояния модуля используйте `A`, если модуль поддерживает запуск или остановку без перезагрузки. Для модулей, которым необходима перезагрузка, оверлей не запускает их на лету. Кнопка `Y` включает или выключает автозапуск модуля при загрузке системы; этот флаг хранится в `/atmosphere/contents/<ID>/flags/boot2.flag`.

Выпуски с живым размытым фоном требуют Ryzhand 2.5.2 и nx-ovlloader 2.0.3-deko3d. После установки загрузчика полностью перезагрузите консоль.

## Сборка

Для сборки требуется установленный devkitPro с `DEVKITPRO`, libnx 4.12.0 и инициализированный подмодуль `libryazhahand-deko`:

```sh
git submodule update --init --recursive
make -j"$(nproc)"
```

Сборка создаёт `ovlSysmodules.ovl` в корне репозитория. В конец файла добавляется сигнатура `RYZH`.

## Проверка локализации

```sh
python3 scripts/check_translation_lengths.py
```

Скрипт проверяет, что длина каждой русской строки интерфейса не превышает длину исходной английской строки более чем на три видимых символа. Служебные значки шрифта Nintendo Switch не учитываются.

## Лицензия

Проект распространяется по GNU GPL версии 2. См. файл [LICENSE](LICENSE).

<!--RYAZHENKA-ECOSYSTEM-->

## Экосистема Ryazhenka

[![Ryazhenka CFW](https://img.shields.io/badge/Ryazhenka-CFW-c55a2b?style=for-the-badge&logo=nintendoswitch&logoColor=white)](https://github.com/Dimasick-git/Ryzhenka)
[![экосистема все проекты](https://img.shields.io/badge/%D1%8D%D0%BA%D0%BE%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D0%B0-%D0%B2%D1%81%D0%B5%20%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D1%8B-3e6b48?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Dimasick-git/Ryzhenka#-экосистема)
[![Telegram сообщество](https://img.shields.io/badge/Telegram-%D1%81%D0%BE%D0%BE%D0%B1%D1%89%D0%B5%D1%81%D1%82%D0%B2%D0%BE-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/Ryazhenkacfw)

**ovlSysmodules** — часть **Ryazhenka CFW**, раздел «Оверлеи и библиотека».

- **Использует:** [libryazhahand-deko](https://github.com/Dimasick-git/libryazhahand-deko).
- **Используется в:** [Ryazhenka](https://github.com/Dimasick-git/Ryzhenka).
- Карта связей и список проектов — в [хабе Ryzhenka](https://github.com/Dimasick-git/Ryzhenka#-экосистема).

EN: part of the [Ryazhenka CFW](https://github.com/Dimasick-git/Ryzhenka) ecosystem for Nintendo Switch.

<!--/RYAZHENKA-ECOSYSTEM-->
