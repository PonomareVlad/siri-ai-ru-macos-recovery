# Диагностика Siri AI

**Язык:** [English](DIAGNOSTICS.md) | Русский

[Назад к README](../README.ru.md)

`Siri-AI-Diagnostics.command` — диагностический скрипт для macOS 27.x. Он не изменяет настройки Siri, языка или eligibility и не перезапускает сервисы.

## Что проверяется

- версия macOS, build и архитектура;
- наличие `/System/Applications/Siri AI.app`;
- глобальный `AppleLanguages`;
- `Session Language` Siri;
- локализация Siri AI / Campo;
- `Generative Assistant isEnabled`;
- восприятие языка через Foundation;
- значения eligibility в `eligibilityd` и `os_eligibility`;
- `SiriAvailability`, orchestration mode и причины ограничений;
- состояние отдельных локальных процессов.

## Запуск

```zsh
chmod +x ./Siri-AI-Diagnostics.command
./Siri-AI-Diagnostics.command
```

Для сохранения отчёта на рабочем столе:

```zsh
./Siri-AI-Diagnostics.command --save
```

Отчёт может содержать пользовательские пути и Runtime-информацию. Перед публикацией проверьте его и удалите персональные данные.

Диагностика читает:

```text
/private/var/db/eligibilityd/eligibility.plist
/private/var/db/os_eligibility/eligibility.plist
```

Для защищённых файлов может потребоваться `sudo`. Скрипт копирует их только для чтения во временный каталог, анализирует копии и удаляет временные данные при завершении. Он не использует `defaults write`, не отправляет Language-notification и не перезапускает Daemons.
