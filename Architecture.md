# Архитектура

Полный пакет — [docs/arch/](https://github.com/devpilgrin/berimor/tree/main/docs/arch) (самодостаточная спецификация + 11 представлений в `views/`). Ниже — карта за пять минут.

## Инварианты

1. **Код решает маршрут.** Модель предлагает значения полей контракта; ветвление — по DSL-условиям в процессе.
2. **Результат без доказательства не коммитится.** Вывод модели проходит медиацию (parse → schema → policy) и только потом пишется в состояние.
3. **Действие — через гейт.** Каждый вызов инструмента проходит capability-слой (allow/deny/подтверждение); «нет» человека — терминально.
4. **Всё журналируется.** SQLite-журнал — источник истины: replay, trace, аудит.

## Компоненты (по крейтам)

| Слой | Крейт | Роль |
|---|---|---|
| Ядро | `berimor-process` | граф шагов, маршрутизация, состояние |
| Медиация | `berimor-mediation` | parse/schema/policy, SGR-контракты |
| Исполнители | `berimor-executors` | llm_structured, code_act (WASM), agent_step, failover |
| Модели | `berimor-model-pool` | провайдеры (HTTP/Ollama/OpenAI/DeepSeek), llama.cpp in-process, GBNF |
| Действия | `berimor-capability` | гейт, jail, Landlock-песочница |
| Память | `berimor-storage` | SQLite-журнал, снапшоты, сессии |
| CLI | `berimor-cli` | run/chat/serve, TUI, каталоги, конфиг |

## Интерактивные диаграммы

Четыре ключевых представления как standalone HTML (тёмная/светлая тема, фокус по узлам, экспорт PNG/SVG/WebM): [docs/arch/views/diagrams/](https://github.com/devpilgrin/berimor/tree/main/docs/arch/views/diagrams) — компонентная карта, жизненный цикл задачи, состояния процесса, шаг через Mediation. Источник истины — JSON-спецификации рядом.

## Решения

Каждое значимое решение (включая отклонённые альтернативы) — в [docs/ADR/](https://github.com/devpilgrin/berimor/tree/main/docs/ADR).
