# Конфигурация

Файлы: глобальный `~/.config/berimor/config.toml` + проектный `.berimor/config.toml` (проектный сильнее). Секреты — отдельно: `~/.config/berimor/secrets.env`.

## Провайдеры

```toml
[[providers]]
name = "deepseek"
base_url = "https://api.deepseek.com"
model = "deepseek-chat"
api_key_env = "DEEPSEEK_API_KEY"   # имя переменной, не ключ
tier = "strong"                    # strong|weak — пул выбирает по классу
default = true
response_format = "json_object"    # none|json_object|json_schema|grammar

[[providers]]
name = "local-gemma"
model_path = "/path/to/model.gguf" # автономный llama.cpp (сборка с local-inference)
tier = "weak"
response_format = "json_schema"    # → GBNF-грамматика, сэмплер первым
local_ctx_tokens = 8192            # контекст локального (с 0.35.2)
```

Поддержка constrained decoding: OpenAI-совместимые — strict `json_schema`; Ollama — `format` со схемой; DeepSeek — только `json_object` (факт по живым вызовам); llama.cpp in-process — GBNF.

## Агентный цикл

```toml
[agent]
max_turns = 32                 # потолок ходов на сообщение/шаг
tool_result_max_chars = 8000   # pruner наблюдений; 0 = выкл
compact_threshold_chars = 100000  # compaction истории чата; 0 = выкл
breaker_failures = 3           # circuit breaker: сбоев подряд до размыкания; 0 = выкл
breaker_cooldown_secs = 120    # секунд до полуоткрытой пробы
response_cache = true          # кэш ответов по точному хэшу; кэш-файл <storage>.cache.db

[memory]
qdrant_url = "http://127.0.0.1:6333"  # HNSW-поиск фактов вместо SQLite-скана
qdrant_collection = "berimor_facts"
qdrant_api_key_env = "QDRANT_API_KEY"  # ИМЯ переменной, не значение    # секунд до полуоткрытой пробы  # compaction чата; 0 = выкл
```

## Правила (с 0.37.0)

Естественно-языковые стандарты в markdown, подмешиваемые в контекст всех шагов с моделью ДО генерации (мягкий слой; жёсткий — медиация):

- глобальные: `~/.config/berimor/rules/*.md`
- проектные: `.berimor/rules/*.md` — сильнее (идут позже в контексте)

Файлы в каталоге — по имени. Пример: `style.md` с «в поле summary всегда начинай с …» — правило доходит до модели в каждом вызове (проверено живым прогоном).

## Песочница

```toml
[sandbox]
landlock = "auto"   # off|auto|require (require — fail-closed)
```

## Контракты из конфигурации

```toml
[[contracts]]
name = "MeetingMinutes"
description = "протокол встречи"
schema = { type = "object", properties = { ... }, required = [...] }
```

Доступны в `llm_structured`, `code_act`, `agent_step` наряду с кодовыми; медиация — та же.

## Память

```toml
[memory]
session_context = true        # выдержки прошлых сессий в контекст
session_search_limit = 3
facts_search_limit = 5
entity_graph = true
embeddings = false            # семантика фактов (опционально)
tool_writes = false           # писать ли память инструментами
```

Полный справочник: `berimor config show` печатает вычисленный конфиг.
