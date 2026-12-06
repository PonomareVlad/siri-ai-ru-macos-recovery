# Технический порядок Recovery

**Язык:** [English](TECHNICAL.md) | Русский

[Назад к README](../README.ru.md)

Этот документ описывает `Siri-AI-EU-Recovery.command`. Проверка проводилась на Apple Silicon Mac с macOS 27.0.1, build 26A434, при наличии `/System/Applications/Siri AI.app`.

## Основной успех

Изменение только `AppleLanguages` оказалось недостаточным. Проверенный порядок объединяет три действия:

1. перезагрузка процессов `cfprefsd` делает временную английскую конфигурацию видимой для чтения;
2. после notifications существующий `eligibilityd` остаётся примерно на 15 секунд;
3. затем запускается экземпляр с новым PID и eligibility пересчитывается заново.

## Preflight

Скрипт проверяет:

- архитектуру `arm64`;
- macOS версии `27.x`;
- наличие `/System/Applications/Siri AI.app`;
- успешный доступ к `sudo`.

До прохождения preflight язык и eligibility не изменяются. Скрипт запускается обычным вошедшим пользователем, а не целиком через `sudo`.

## Eligibility

Скрипт только читает два существующих snapshot-файла:

```text
/private/var/db/eligibilityd/eligibility.plist
/private/var/db/os_eligibility/eligibility.plist
```

Он не создаёт заменяющие plists и не записывает ответы вручную.

Проверяемые целевые значения:

| Значение | Ожидается |
| --- | ---: |
| `GREYMATTER` | 4 |
| `AMERICIUM` | 4 |
| `SIRI_MODE` | 4 |
| `MATCH` | 3 |
| `HAS_LINWOOD` | 3 |
| `LINWOOD_AVAILABILITY` | 1 |

## Временная английская конфигурация

Если пересчёт требуется, Siri AI закрывается и устанавливаются:

```text
com.apple.assistant.backedup / Session Language = en-US
com.apple.siri.generativeassistantsettings / isEnabled = true
NSGlobalDomain / AppleLanguages = [en-US, ru-RU]
```

Siri остаётся на `en-US`, а русская локаль временно находится второй в списке.

После перезагрузки CFPrefs скрипт отправляет:

```text
AppleLanguagePreferencesChangedNotification
AFLanguageCodeDidChangeDarwinNotification
```

Затем запускается новая процедура перезапуска `eligibilityd`. Одну дополнительную попытку скрипт выполняет при необходимости.

## Финальная русская конфигурация

После успешной локальной проверки устанавливается:

```text
NSGlobalDomain / AppleLanguages = [ru-RU, en-US, en-RU]
com.apple.assistant.backedup / Session Language = en-US
com.apple.siri.generativeassistantsettings / isEnabled = true
com.apple.campo / AppleLanguages = [ru-RU]
```

Таким образом macOS и Siri AI получают русскую локализацию, а Siri остаётся на `en-US`.

После установки финальной конфигурации скрипт намеренно не отправляет дополнительные глобальные Language-notification. Затем он перезапускает выбранные процессы пользователя и проверяет `SiriAvailability` до 120 секунд.

## Коды выхода

| Код | Значение |
| ---: | --- |
| `1` | Ошибка preflight |
| `2` | Не подтверждено английское состояние Foundation |
| `3` | Не найден новый PID при первой попытке |
| `4` | Не найден новый PID при повторной попытке |
| `5` | Не достигнут полный локальный eligibility-состояние |
| `6` | Eligibility откатился сразу после русской финальной конфигурации |
| `130` | Перехвачен сигнал `INT`, `TERM` или `HUP` |

## Ограничения

Eligibility может измениться после перезагрузки, обновления macOS или последующей серверной проверки. Скрипт не управляет облачной доступностью, аккаунтом, поставкой моделей или будущими версиями macOS.

Он не изменяет SIP, `/System`, сетевое окружение, сервисы Privacy Relay, модели или системные файлы Apple.
