# Безопасность

## Слои (изнутри наружу)

1. **Медиация** — состояние пишется только проверенным (см. [[Mediation]]).
2. **Capability-гейт** — каждое действие инструмента: allow / deny (статический список) / подтверждение. Режимы: smart (по умолчанию), allowlist (`berimor allow`), strict. Отказ человека — терминален, цикл не обходит переформулировкой.
3. **Jail** — файловые инструменты ограничены рабочей областью (лексическая проверка границы + раскрытие `~`).
4. **Landlock-песочница** (с 0.36.0, Linux) — `terminal.exec`/`terminal.start` замыкаются ядром: запись только в область (+/tmp, /dev), системные каталоги read-only, правила наследуются потомками. `[sandbox] landlock = off|auto|require`; `require` — fail-closed (ядро без Landlock → команда не запускается). Сеть покрывает гейт (allow-лист хостов), сетевые правила Landlock ABI v4+ — в планах.
5. **WASM-песочница code_act** — программы модели исполняются в QuickJS/wasm32-wasip1 без сети и FS; инструменты — только через хост-функции гейта.
6. **Секреты** — ключи в `secrets.env`; маскировщик режет их из наблюдений и журнала; policy-стадия медиации ловит утечку в выводе модели (эскалация без повтора).

## Цепочка поставки

- Релизные бинарники подписаны sigstore; SHA-256 публикуются в релизе и впинываются в npm-пакет.
- `release-evidence.json` + `release-smoke-*.json` + SBOM (CycloneDX ×2: cargo + npm) в каждом релизе.
- Плагины — только подписанные из каталога (`berimor plugin install`); локальные — с явным `--allow-unsigned`.
- Скиллы/субагенты: `berimor skill lint` + манифест `permissions` (net/exec/fs-write/spawn), fail-closed при установке; `berimor skill review` — мультимодельное ревью содержимого как недоверенных данных.

## Отчётность

Уязвимости — через [SECURITY.md](https://github.com/devpilgrin/berimor/blob/main/SECURITY.md). Независимый аудит: [docs/audit-2026-07-31.md](https://github.com/devpilgrin/berimor/blob/main/docs/audit-2026-07-31.md) — все находки закрыты или осознанно задокументированы.

## Rego-политика (0.41.0)

Внешний OPA/Rego-файл поверх статических правил гейта — через regorus
(in-process, без sidecar). Конфиг: `[gate] rego_policy = "policy.rego"`,
`environment = "prod"`. Политика видит `input.tool`, `input.args`,
`input.mutates`, `input.environment`; контракт — `package berimor`,
`deny contains msg if { ... }`. Может только запрещать строже статики;
ошибка вычисления — fail-closed.
