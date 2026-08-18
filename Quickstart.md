# Quickstart

## Первый чат

```sh
berimor chat
```

Слеш-команды: `/help`, `/skills`, `/agents`, `/mouse` (режим выделения), `/copy` (последний ответ в буфер).

## Первый процесс

`hello.yaml`:

```yaml
process: hello
version: 1
steps:
  - id: classify
    type: llm_structured
    contract: ClassificationOut
    input: { text: "{{input.text}}" }
  - id: review
    type: human_gate
    if: "state.classify.risk >= 7"
    reason: "высокий риск"
  - id: answer
    type: llm_structured
    contract: FinalAnswer
    input: { text: "{{input.text}}" }
```

```sh
berimor run hello.yaml --input '{"text": "Клиент просит возврат"}'
berimor trace   # последний прогон: ходы, медиация, гейты
```

Что произойдёт: шаг `classify` вернёт JSON по контракту (медиация проверит схему и политику), маршрут по `risk` решит КОД (не модель), при risk ≥ 7 — вопрос человеку. Полный след — в журнале SQLite (`.berimor/berimor.db`).

## Дальше

- Процессы и шаги (llm_structured, code_act, agent_step, tool, human_gate, if/switch/foreach): [[Process-Engine]]
- Свободный агентный цикл и его стражи: [[Process-Engine#свободный-цикл-agent_step]]
- Конфиг-контракты (`[[contracts]]` в config.toml) — свои контракты без пересборки: [[Configuration]]
- Каталоги скиллов и субагентов: [[Extensions]]
