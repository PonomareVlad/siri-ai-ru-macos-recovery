<p align="center">
  <img src="assets/siri-ai-eu-social-preview.jpg" alt="Siri AI EU macOS Recovery" width="100%">
</p>

<h1 align="center">Siri AI EU macOS Recovery</h1>

<p align="center">
  <strong>Включение Siri AI (Apple Intelligence) на компьютерах Apple Silicon в ЕС с русской локализацией macOS 27.x</strong>
</p>

<p align="center">
  <a href="README.md">English</a> ·
  <a href="docs/TECHNICAL.ru.md">Технические детали</a> ·
  <a href="docs/DIAGNOSTICS.ru.md">Диагностика</a> ·
  <a href="docs/VALIDATION.ru.md">Проверки</a> ·
  <a href="https://github.com/mattisklein/siri-ai-eu-macos-recovery/releases">Релизы</a>
</p>

<p align="center">
  <img alt="Платформа: macOS 27.x Apple Silicon" src="https://img.shields.io/badge/platform-macOS%2027.x%20%7C%20Apple%20Silicon-000000?style=flat-square&logo=apple">
  <img alt="Проверено на macOS 27.0.1 build 26A434" src="https://img.shields.io/badge/verified-macOS%2027.0.1%20(26A434)-2ea44f?style=flat-square">
  <img alt="Лицензия: MIT" src="https://img.shields.io/badge/license-MIT-blue?style=flat-square">
  <img alt="Документация: English и Русский" src="https://img.shields.io/badge/docs-EN%20%7C%20RU-blue?style=flat-square">
</p>

---

**Язык:** [English](README.md) | Русский

Локальная процедура восстановления Siri AI на компьютерах Apple Silicon с macOS 27.x в конфигурации языка и региона, которая обычно не проходит eligibility-проверку. Воспроизведённый в проекте порядок оставляет Siri на `en-US`, временно пересчитывает eligibility при английском основном языке и затем устанавливает macOS и интерфейс Siri AI на русский.

Финальный скрипт `Siri-AI-EU-Recovery.command` публикуется в проверенном виде. В репозитории находятся только скрипт и документация; личные диагностические данные и результаты исследований исключены.

**Неофициальный проект сообщества, не связанный с Apple.** Внутренние службы, ключи и уведомления могут измениться. Нельзя гарантировать работу на будущих версиях macOS или с другими устройствами и аккаунтами.

## Требования

| Требование | Значение |
| --- | --- |
| Аппаратная платформа | Apple Silicon; требуется `arm64` |
| Система | macOS `27.x`; другие основные версии отклоняются |
| Проверенная конфигурация | macOS 27.0.1, build 26A434 |
| Системное приложение | `/System/Applications/Siri AI.app` должно уже существовать |
| Права | Обычный вошедший в macOS пользователь с доступом к `sudo` |
| Финальная конфигурация | macOS на русском, Siri на `en-US`, Siri AI / `com.apple.campo` на русском |

Финальный список языков фиксирован: `ru-RU, en-US, en-RU`. Скрипт не сохраняет произвольную предыдущую конфигурацию и не восстанавливает её автоматически. Запишите текущие языковые настройки, если планируете вернуться к ним позже.

## Быстрый запуск

Краткая инструкция: [Русский](START-RU.txt) | [English](START-HERE.txt).

Выбор языка инструкции не меняет системные настройки. Консольные сообщения скрипта находятся на русском. Его конечная конфигурация: macOS и Siri AI на русском, Siri на `en-US`.

1. Скачайте `Siri-AI-EU-Recovery-FINAL.zip` из раздела Releases и распакуйте в папку Downloads.
2. Просмотрите скрипт и эту документацию, завершите активные задачи Siri AI и запускайте только один экземпляр recovery за раз.
3. Откройте Terminal и выполните:

```zsh
chmod +x "$HOME/Downloads/Siri-AI-EU-Recovery/Siri-AI-EU-Recovery.command"
"$HOME/Downloads/Siri-AI-EU-Recovery/Siri-AI-EU-Recovery.command"
```

Запускайте весь скрипт как обычный вошедший пользователь, не через `sudo`. Скрипт запрашивает только необходимые привилегированные операции. Не запускайте параллельные экземпляры и не добавляйте recovery в автоматический запуск.

## Технический принцип

Успешный порядок состоит из обновления состояния CFPrefs, примерно 15 секунд распространения языковых настроек, последующего перезапуска `eligibilityd` и финальной русской конфигурации.

Временная конфигурация:

```text
NSGlobalDomain / AppleLanguages = [en-US, ru-RU]
com.apple.assistant.backedup / Session Language = en-US
com.apple.siri.generativeassistantsettings / isEnabled = true
```

Затем скрипт устанавливает финальную конфигурацию:

```text
NSGlobalDomain / AppleLanguages = [ru-RU, en-US, en-RU]
com.apple.campo / AppleLanguages = [ru-RU]
```

Подробности и коды выхода приведены в [docs/TECHNICAL.ru.md](docs/TECHNICAL.ru.md).

## Перезагрузка и ограничения

После обычной перезагрузки eligibility может снова измениться. В этом случае процедуру нужно выполнить повторно. Не существует постоянного патча или гарантии сохранения состояния после перезагрузки и обновления macOS.

Локальный eligibility и фактическая доступность Siri/облачных функций — разные проверки. Локальный успех не гарантирует модели, облачные ответы или доступность всех функций Siri AI.

## Безопасность

Recovery изменяет пользовательские настройки и перезапускает выбранные локальные процессы. Он не изменяет SIP, `/System`, сетевые конфигурации, модели и системные файлы Apple. Ответы eligibility только читаются; отсутствующие снимки создаёт Apple `eligibilityd`.

Скрипт может создать на рабочем столе отчёт и журнал распространения настроек. Эти файлы могут содержать личные данные, имена устройств, локальные пути и Runtime-информацию. Перед публикацией их нужно проверить и обезличить.

Подробности проверок: [docs/VALIDATION.ru.md](docs/VALIDATION.ru.md).

## Лицензия

Скрипт и документация доступны по [MIT-лицензии](LICENSE). Apple software, системные файлы, модели и другие системные ресурсы не входят в репозиторий.
