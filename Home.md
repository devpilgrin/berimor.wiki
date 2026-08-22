# berimor — вики

**Модель думает. Код решает.** Детерминированное агентное ядро на Rust: процессы на графах шагов, обязательные контракты с медиацией, capability-гейт на действия, полный журнал. Локальные и облачные модели — через пул.

## Карта вики

| Страница | О чём |
|---|---|
| [[Installation]] | Установка, обновление, бутстрап |
| [[Quickstart]] | Первый процесс и первый чат за 5 минут |
| [[Architecture]] | Карта архитектуры и инварианты |
| [[Process-Engine]] | Процессы, шаги, контракты, свободный цикл |
| [[Mediation]] | Почему вывод модели не пишется в состояние напрямую |
| [[Security]] | Capability-гейт, Landlock, секреты, поставка |
| [[Configuration]] | config.toml: провайдеры, agent, sandbox, memory |
| [[Extensions]] | Скиллы, субагенты, плагины, каталоги |
| [[MCP-Server]] | berimor как MCP-сервер для внешних агентов |
| [[Releases]] | Порядок релизов, evidence, совместимость |

## Быстрые ссылки

- Репозиторий: [devpilgrin/berimor](https://github.com/devpilgrin/berimor)
- Архитектурный пакет: [docs/arch/](https://github.com/devpilgrin/berimor/tree/main/docs/arch) (+ интерактивные диаграммы в `docs/arch/views/diagrams/`)
- ADR: [docs/ADR/](https://github.com/devpilgrin/berimor/tree/main/docs/ADR)
- Каталоги: [berimor-skills](https://github.com/devpilgrin/berimor-skills) · [berimor-agents](https://github.com/devpilgrin/berimor-agents) · [berimor-plugins](https://github.com/devpilgrin/berimor-plugins)

## Статус

Активная разработка; текущая линия — 0.36.x. Сводка испытаний и полевых отчётов: [[Releases]].
