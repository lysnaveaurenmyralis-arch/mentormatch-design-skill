# Компоненты и ключи

Этот файл выгружает Claude через Figma MCP (см. задание ниже). Пока ключи не выгружены, в таблицах стоит ВСТАВИТЬ_КЛЮЧ. Не выдумывай ключи: без ключа сказать об этом и остановиться.

Как выгрузить (в Claude Code, с подключённым Figma):
«Прочитай файл Mentor Match <ссылка>, страница Design System. Для каждого компонента и набора вариантов выпиши имя, node id, ключ (key), свойства вариантов со всеми значениями. Сохрани в references/keys.md таблицами.»

## Button (набор вариантов)
Свойства:
| Свойство | Значения |
|---|---|
| Type | Primary, Secondary (в файле могут быть ещё Text и Destructive [проверить]) |
| State | Default, Hover, Pressed, Focus, Disabled, Loading |

Размеры: высота 48, padding 24 по бокам и 12 сверху и снизу, gap 8, радиус 24, текст Body.
Подпись по умолчанию: «Продолжить». В состоянии Loading подпись «Загрузка…».

| Что | node id | key |
|---|---|---|
| Button (набор) | ВСТАВИТЬ_NODE_ID | ВСТАВИТЬ_КЛЮЧ |
| Type=Primary, State=Default | ВСТАВИТЬ_NODE_ID | ВСТАВИТЬ_КЛЮЧ |
| Type=Secondary, State=Default | ВСТАВИТЬ_NODE_ID | ВСТАВИТЬ_КЛЮЧ |

Когда какой тип брать:
- Primary: одно главное действие экрана.
- Secondary: второстепенное действие рядом с главным.

Цвета по состояниям (Primary): Default primary/500, Hover primary/600, Pressed primary/700, Focus primary/500 с кольцом primary/900 3 px Outside, Disabled neutral/300 с текстом neutral/500, Loading primary/500.
Цвета по состояниям (Secondary): заливка neutral/white, обводка primary/500 толщиной 2 Inside, текст primary/500; Hover заливка primary/100; Pressed заливка primary/200; Disabled заливка neutral/100 с обводкой neutral/300.

## Input (набор вариантов)
Состояния: Default, Focus, Filled, Error, Disabled.
Части: подпись над полем (стиль Body), поле, подсказка или текст ошибки под полем (стиль Small).
Обводка поля: neutral/500 (не светлее, иначе нет 3:1). Фокус: обводка primary/500. Ошибка: обводка и текст ошибки semantic/error.
Пример подписи: «Email или телефон», placeholder «Введите email».

| Что | node id | key |
|---|---|---|
| Input (набор) | ВСТАВИТЬ_NODE_ID | ВСТАВИТЬ_КЛЮЧ |

## Ещё нет (добавлять по мере появления)
Checkbox, Radio, Switch, Dropdown, Header, Sidebar или Tabs, Footer, Card, List item, Table row, Modal, Toast, Inline alert, Empty state.
