# Установка

## Быстрый путь (npm)

```sh
npm install -g berimor        # бутстрап скачает подписанный бинарник под вашу платформу
berimor --version
```

Платформы: linux-x64, linux-arm64, darwin-arm64, win32-x64. Бинарник подписан (sigstore), хэши публикуются в релизе; бутстрап сверяет SHA-256 перед первой установкой.

## Обновление

```sh
npm install -g berimor@latest
```

## Из исходников

```sh
git clone https://github.com/devpilgrin/berimor && cd berimor
cargo build --release -p berimor-cli
# с локальным инференсом (llama.cpp, GGUF):
cargo build --release -p berimor-cli --features local-inference
```

## Первый запуск

```sh
berimor setup        # мастер: провайдер, ключ (в secrets.env, не в конфиге)
berimor chat         # TUI-чат
```

Ключи провайдеров — только в `~/.config/berimor/secrets.env` (не коммитить, не логировать). См. [[Configuration]] и [[Security]].
