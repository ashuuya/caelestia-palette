# Caelestia Palette

Общий палитровый модуль для QML-приложений Caelestia, работающих вне shell.
Читает `~/.local/state/caelestia/scheme.json`, отдаёт 120 ролей палитры и те же
помощники `layer()` / `alterColour()` / `on()`, что и `services/Colours.qml`
shell. Следит за файлом и перекрашивает потребителей на лету, в тёмной и
светлой темах.

Версия: **0.2.0**. Лицензия: **GPL-3.0-or-later**.

0.2.0: синглтон переименован из `Palette` в `CaelestiaPalette` (breaking),
импорт стал без пространства имён; hex-роли нормализуются в нижний регистр,
битая роль даёт ошибку; добавлены тесты на невалидный JSON, битую роль и
смену только обоев.

## Требования

- Quickshell (модуль исполняется внутри Quickshell, не в `qmltestrunner`);
- установленный `caelestia-shell` — модули `Caelestia.Config` (прозрачность) и
  `Caelestia.Images` (яркость обоев);
- действующий `scheme.json`, созданный Caelestia. Своей палитры и fallback у
  модуля нет.

## Подключение

Модуль подключается как git-submodule в `extern/caelestia-palette`:

```
git submodule add https://github.com/ashuuya/caelestia-palette.git extern/caelestia-palette
```

Импорт обычный, относительный:

```qml
import "extern/caelestia-palette"
```

Синглтон называется `CaelestiaPalette` и не конфликтует со встроенным value
type QtQuick `Palette`:

```qml
Rectangle {
    color: CaelestiaPalette.layer(CaelestiaPalette.colours.surface, 0)

    Text {
        color: CaelestiaPalette.on(CaelestiaPalette.colours.surface)
        text: "Caelestia"
    }
}
```

## API

Синглтон `CaelestiaPalette`:

| Имя | Тип | Описание |
|---|---|---|
| `colours` | `var` | объект со всеми 120 ролями `scheme.json`; значения всегда `#rrggbb` в нижнем регистре |
| `mode` | `string` | `"dark"` или `"light"`, из `scheme.json` |
| `ready` | `bool` | палитра загружена и валидна |
| `error` | `string` | причина, если `ready === false`; иначе пусто |
| `wallLuminance` | `real` | яркость текущих обоев из `Caelestia.Images`; меняется и без `changed` |
| `changed()` | сигнал | `scheme.json` перечитан и применён; смена только обоев его не шлёт |

Функции:

| Вызов | Описание |
|---|---|
| `layer(colour, layer)` | `layer === 0` — базовый слой с альфой `transparency.base`; `1..N` — `alterColour()` с альфой `transparency.layers`. При выключенной прозрачности возвращает цвет без изменений. |
| `alterColour(colour, alter)` | форма SPEC: альфа `alter`, номер слоя по умолчанию `1` |
| `alterColour(colour, alter, layer)` | форма shell: альфа `alter`, явный номер слоя |
| `on(colour)` | контрастный текст: светлый на тёмном, тёмный на светлом |

Коэффициенты и эвристики взяты из `services/Colours.qml` без изменений;
расхождение с shell считается багом. Прозрачность (`enabled` / `base` /
`layers`) берётся из `Caelestia.Config`, поэтому `layer()` ведёт себя так же,
как в shell.

## Ошибки

Если `scheme.json` отсутствует, не читается, невалиден или содержит роль не в
формате 6 hex-символов, модуль не падает и не подставляет цвета:
`ready === false`, в `error` — текст причины, `colours` пуст. Потребитель обязан
показать ошибку. Восстановление файла подхватывается на лету, как и любое
изменение палитры.

## Пример

```
qs -p example
```

Пример показывает режим, роли, слои `layer()`, текст `on()` и счётчик
перезагрузок `scheme.json`. Для проверки без живой палитры можно подставить
фикстуры:

```
env XDG_STATE_HOME=/tmp/palette-demo qs -p example
```

предварительно положив `tests/fixtures/scheme-dark.json` в
`/tmp/palette-demo/caelestia/scheme.json`.

## Тесты

```
./tests/run.sh
```

Набор запускается внутри Quickshell (`qs -p tests/run`), потому что
`qmltestrunner` не видит статически слинкованный плагин Quickshell. Проверяются
обе темы, отсутствие файла, невалидный JSON и битая роль: 120 ролей, нижний
регистр hex, значения `layer()` / `alterColour()` / `on()` против эталона,
выведенного из shell, сигнал `changed` и живая перезагрузка файла. Отдельно
проверяется, что смена только обоев меняет `wallLuminance`, но не шлёт
`changed`.

## Лицензия

Caelestia Palette распространяется под GNU General Public License v3.0 или
позднее (GPL-3.0-or-later). Полный текст — в `LICENSE`. Каждый исходный файл
несёт заголовок `SPDX-License-Identifier: GPL-3.0-or-later`. Потребитель должен
быть совместим с GPL-3.0.
