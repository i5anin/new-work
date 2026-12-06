
**ЦКП:** Русскоязычная база объяснений и примеров frontend-разработки для обучения и ежедневной справки.

<p align="center">
  <img src=".github/assets/frontend-core-cover.svg" alt="Frontend Core — основы, практика и устройство веб-приложений" width="100%" />
</p>

<p align="center">
  <strong>Разобраться в основах. Проверить на примере. Применить в своём проекте.</strong>
</p>

<p align="center">
  <a href="#что-внутри">Разделы</a> ·
  <a href="#быстрый-запуск">Запустить локально</a> ·
  <a href="docs/javascript/async.md">Разбор Event Loop</a> ·
  <a href="#как-дополнить-материалы">Дополнить материалы</a>
</p>

**Frontend Core** — русскоязычная база материалов по фронтенд-разработке на VitePress. Здесь собраны объяснения, примеры кода и заметки: от типов JavaScript и браузерных API до устройства приложений, безопасности и работы команды.

Материалы можно читать прямо в GitHub или открыть как сайт с поиском, боковой навигацией, оглавлением страницы и переключением светлой и тёмной темы.

## Что внутри

<img src=".github/assets/frontend-core-map.svg" alt="Восемь направлений: JavaScript, TypeScript, HTML и CSS, Vue, системный дизайн, инфраструктура и безопасность, анализ, организация работы" width="100%" />

| Направление | Что разбирается |
|---|---|
| [JavaScript](docs/javascript/index.md) | Синтаксис, типы, асинхронность, объекты, ООП, функциональное программирование, Browser API и внутреннее устройство |
| [TypeScript](docs/typescript/index.md) | Типизация, типы данных, объединения и пересечения, интерфейсы, дженерики |
| [HTML / CSS](docs/html-css/index.md) | Позиционирование, Flexbox и Grid, БЭМ, псевдоклассы, адаптивность, анимации, DOM и CSSOM |
| [Vue](docs/vue/index.md) | Options и Composition API, компоненты, слоты, Provide / Inject, Render, Store, Router, i18n |
| [Системный дизайн](docs/system-design/index.md) | Протоколы, модели данных, паттерны, KISS / DRY / SOLID, SPA / SSR / SSG |
| [Инфраструктура и безопасность](docs/infra-security/index.md) | GitLab, сборка, конфигурация, аутентификация и защита клиента |
| [Анализ и проектирование](docs/analysis/index.md) | Анализ задачи, декомпозиция и проектирование решений |
| [Организация и управление](docs/management/index.md) | Организация работы, команда и интервью |

## С чего начать

- **Повторить основу языка:** [синтаксис и типы данных](docs/javascript/syntax-and-types.md).
- **Понять порядок выполнения кода:** [асинхронное программирование](docs/javascript/async.md).
- **Разобраться с вёрсткой:** [HTML и CSS](docs/html-css/index.md).
- **Перейти к компонентам приложения:** [раздел Vue](docs/vue/index.md).
- **Подготовить техническое обсуждение:** [системный дизайн](docs/system-design/index.md) и [анализ задачи](docs/analysis/task.md).

Порядок свободный: можно пройти по разделам или найти конкретную тему поиском на сайте.

## Быстрый запуск

Нужны **Node.js 20.19+** и npm. Требование среды указано в [package.json](package.json).

```bash
git clone https://github.com/i5anin/new-work.git
cd new-work
npm ci
npm run docs:dev
```

Открыть **[http://localhost:4173](http://localhost:4173)**. При изменении Markdown-страниц сайт обновляется автоматически.

Сценарий разработки использует фиксированный порт `4173` и завершится ошибкой, если он занят. Параметр `--host 0.0.0.0` в сценариях разработки и предпросмотра также делает сайт доступным в локальной сети.

### Сборка сайта

```bash
npm run docs:build
npm run docs:preview
```

Готовый сайт появится в `docs/.vitepress/dist/`. Предпросмотр сборки также открывается на порту `4173`; сначала остановите сервер разработки.

## Как устроен репозиторий

```text
docs/
├── .vitepress/config.ts     # Название, поиск, меню и боковая навигация
├── index.md                # Главная страница сайта
├── javascript/             # Язык и браузерная среда
├── typescript/             # Типизация
├── html-css/               # Разметка и стили
├── vue/                    # Компоненты и приложение
├── system-design/          # Архитектурные темы
├── infra-security/         # Сборка, инфраструктура и безопасность
├── analysis/               # Анализ и проектирование
└── management/             # Организация работы
```

Сайт собирается из `docs/`. Его конфигурация находится в [docs/.vitepress/config.ts](docs/.vitepress/config.ts); команды запуска — в [package.json](package.json).

## Как дополнить материалы

1. Создать ветку и добавить или исправить Markdown-страницу в соответствующем разделе `docs/`.
2. Для новой темы добавить ссылку в индекс раздела и, если нужна боковая навигация, в `docs/.vitepress/config.ts`.
3. Проверить примеры кода и внутренние ссылки, выполнить `npm run docs:build`.
4. Открыть запрос на слияние с кратким описанием изменения.

Объяснение должно помогать понять причину и применение решения. Если пример имеет ограничения или зависит от среды выполнения, укажите это рядом с ним.

---

[Открыть JavaScript](docs/javascript/index.md) · [Открыть Vue](docs/vue/index.md) · [Автор](https://github.com/i5anin)

## Dependency maintenance

The npm lockfile is tracked so installations and security audits use the same
dependency graph. VitePress 1.x uses patched Vite 6.4.6 through an override until
its parent dependency is updated. Validate with `npm ci`, `npm audit` and
`npm run docs:build` before changing this override.
