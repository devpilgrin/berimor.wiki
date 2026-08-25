# Релизы

## Линия 0.28–0.36 (август 2026)

| Версия | Тема |
|---|---|
| 0.28.0 | Полевой отчёт macOS (BR-01..07), конфиг-контракты `[[contracts]]` |
| 0.29.0 | Нормализатор формы хода свободного цикла |
| 0.30.0 | SGR: risk_factors перед risk; `response_format` у провайдеров |
| 0.31.0 | GBNF-конвертер для автономного llama.cpp |
| 0.32.0 | Governance расширений: permissions+lint, мультимодельное review, release-evidence |
| 0.33.0 | Пентест-фикстура с PoC-валидацией; deny гейта = наблюдение хода |
| 0.34.0 | Бюджет ходов: страж зацикливания (StuckLoop), `[agent] max_turns` 12→32 |
| 0.35.0–.2 | TUI: полоса прокрутки (интерактивная), чистое выделение; EOF-ремонт медиации; контекст локального 8192 |
| 0.36.0 | Заимствования из DeepSeek Harness: pruner наблюдений, Landlock-песочница, compaction чата |
| — | Волна M (фронтенд): tools/dag-builder.html — визуальный конструктор процессов (без релиза ядра) |
| 0.47.0 | Волна J (каталожная): скилл security-pentest-ru в berimor-skills, ядро без релиза |
| 0.48.0 | Волна K: TUI — drag ползунка следует за указателем до отпускания кнопки |
| 0.46.0 | Волна I: федеративный журнал — `berimor journal export/import`, sha256-свёртка, коллизия → -imported-N |
| 0.45.0 | Волна H: сетевые правила Landlock (ABI 4+): `[sandbox] network=restrict`, порты connect/bind |
| 0.44.0 | Волна G: ACP-адаптер — berimor как внешний агент для Zed/редакторов (stdio NDJSON) |
| 0.43.0 | Волна F: berimor как GitHub App — вебхуки в serve, JWT/installation token, ответ комментарием (docs/marketplace/ghapp.md) |
| 0.42.0 | Волна E: Qdrant-адаптер Facts (HNSW), кэш ответов по точному хэшу — план волн закрыт |
| 0.41.0 | Волна D: Rego-правила capability-гейта (`[gate] rego_policy`, regorus in-process) |
| 0.40.0 | Волна C: LLM-as-a-Judge в eval (`--judge`, `judge_score`, CI-гейт `--judge-threshold`) |
| 0.39.0 | Волна B: `berimor otlp` — прогон как трейс OTLP/HTTP (Jaeger/Tempo/Langfuse) |
| 0.38.0 | Волна A: circuit breaker провайдеров (skip + half-open + алерт), атрибуция стоимости (`model_usage`, `berimor cost`) |
| 0.37.0 | По мотивам Harness AI 3.0: слой правил (`.berimor/rules/`), `berimor mcp-serve` (MCP наружу), GitHub Action `devpilgrin/berimor-action@v1` |

## Порядок релиза

`scripts/release.sh <ver>` → CI собирает 4 платформы, подписывает (sigstore), считает SHA-256, кладёт `release-evidence.json` + `release-smoke-linux-x64.json` + SBOM, публикует в GitHub Releases и npm — атомарно. Релизы immutable: перевыпуск тега невозможен, только следующая версия.

## Совместимость

Внутри 0.x: конфиги и процессы обратносовместимы (новые поля — с дефолтами); исключения объявляются в changelog коммита. Проверка после обновления: `berimor config show` + `berimor run` вашего эталонного процесса + `berimor trace`.
