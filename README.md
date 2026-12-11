# Mentor Match: дизайн-скилл для Claude

Скилл для Claude Code: сборка веб-макетов (1440 px) в Figma на дизайн-системе Mentor Match
(платформа, где ученик находит ментора и записывается на пробный урок 25 минут).

## Установка

    /plugin marketplace add YOUR_GITHUB_NICK/mentormatch-design-skill
    /plugin install mentormatch@mentormatch-design-skill

После установки перезапустите Claude Code и подключите Figma (плагин или коннектор Figma).
Скилл срабатывает сам, когда речь идёт о сборке экрана, выборе компонента, цвета или отступа.

## Обновление

    /plugin marketplace update mentormatch-design-skill
    /plugin update mentormatch@mentormatch-design-skill

## Что внутри

- `SKILL.md`: железные правила, каталог «что когда брать», чего в системе нет
- `references/product.md`: описание продукта, роли, модули, сценарии
- `references/tokens.md`: цвета, контраст, текстовые стили, отступы, сетка
- `references/keys.md`: компоненты, их свойства и ключи (ключи выгружает Claude через Figma MCP)
- `references/icons.md`: правила для иконок
- `references/changelog.md`: история версий
