# Расширения: скиллы, субагенты, плагины

## Каталоги

| Репозиторий | Содержимое | Команды |
|---|---|---|
| [berimor-skills](https://github.com/devpilgrin/berimor-skills) | 27 скиллов (документы, ревью, инженерные процессы, креатив) | `berimor skill list --available`, `berimor skill install <name>`; в TUI: `/skills` |
| [berimor-agents](https://github.com/devpilgrin/berimor-agents) | 23 субагента (исполнительские и аналитические роли) | `berimor agent list --available`, `berimor agent install <name>`; `/agents` |
| [berimor-plugins](https://github.com/devpilgrin/berimor-plugins) | процессные плагины (подписанные) | `berimor plugin install <name>`; `/plugins` |

## Скиллы

SKILL.md с frontmatter: name, version, description, triggers, `tools` (потолок инструментов), `permissions` (net/exec/fs-write/spawn — с 0.32.0 обязательны, fail-closed при установке). Тело — на русском, команды и код не переводятся.

Проверка автора:

```sh
berimor skill lint path/to/skill     # статические проверки, exit 1 на ошибках
berimor skill review path/to/skill   # мультимодельное ревью (кворум по провайдерам)
```

`review` трактует содержимое как недоверенные данные: каждый настроенный провайдер судит независимо, `fail` любого = `fail` итога.

## Субагенты

agent.yaml + prompt.md: модельный класс (`model_tier: strong` по конвенции каталога), потолок инструментов, бюджеты (ходы/секунды), `allow_spawn: false` по умолчанию. Запуск — инструментом `agents.run` из цикла/процесса.

## Плагины

Процессные пакеты (манифест + процессы), подпись sigstore; локальная установка — только с `--allow-unsigned` (осознанное исключение для разработки).
