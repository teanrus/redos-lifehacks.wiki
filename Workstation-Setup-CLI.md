# CLI для workstation setup

[![License](https://img.shields.io/badge/license-MIT-blue?style=for-the-badge)](/LICENSE)
[![РЕД ОС](https://img.shields.io/badge/РЕД%20ОС-7.3%20|%208.0-red?style=for-the-badge&logo=linux)](https://redos.red-soft.ru/)
[![GitHub Releases](https://img.shields.io/github/downloads/teanrus/redos-lifehacks/total?style=for-the-badge&logo=github)](https://github.com/teanrus/redos-lifehacks/releases)
[![Stars](https://img.shields.io/github/stars/teanrus/redos-lifehacks?style=for-the-badge)](https://github.com/teanrus/redos-lifehacks/stargazers)

Инструкция по `scripts/redos_workstation_setup_tool_cli.sh` — CLI-утилиту для управления установкой компонентов и системной настройкой на РЕД ОС.

## Что это за скрипт

`redos_workstation_setup_tool_cli.sh` работает как командный интерфейс для:

- проверки версии ОС и совместимости (`check-os`);
- просмотра списка доступных компонентов (`list`);
- установки отдельных компонентов и системных шагов (`install`);
- удаления установленных компонентов, если это поддерживается (`remove` / `uninstall`);
- запуска интерактивного сценария с последовательной настройкой рабочего места (`interactive`);
- быстрой диагностики окружения (`doctor`).

## Требования

- `root` / `sudo`
- `bash`
- `dnf`
- `curl`
- `wget`
- `coreutils`
- опционально: `unzip`, `rpm`, `tar`

## Как запустить

```bash
sudo ./scripts/redos_workstation_setup_tool_cli.sh help
```

## Основные команды

### help

Показывает справку по скрипту.

```bash
sudo ./scripts/redos_workstation_setup_tool_cli.sh help
```

### version

Показывает версию CLI.

```bash
sudo ./scripts/redos_workstation_setup_tool_cli.sh version
```

### check-os

Определяет ОС и выводит информацию о совместимости.

```bash
sudo ./scripts/redos_workstation_setup_tool_cli.sh check-os
```

Для машин, где нужен автоматический разбор, можно добавить `--json`.

```bash
sudo ./scripts/redos_workstation_setup_tool_cli.sh --json check-os
```

### list

Показывает полный список компонентов и системных шагов.

```bash
sudo ./scripts/redos_workstation_setup_tool_cli.sh list
```

Чтобы увидеть только совместимые с текущей системой компоненты:

```bash
sudo ./scripts/redos_workstation_setup_tool_cli.sh list --compatible
```

### install

Устанавливает указанный компонент или системный шаг.

```bash
sudo ./scripts/redos_workstation_setup_tool_cli.sh install <component>
```

Поддерживаемые компоненты:

- `base`
- `update-system`
- `kernel`
- `yandex-browser`
- `r7-office`
- `max`
- `liberation-fonts`
- `chromium-gost`
- `sreda`
- `vk-messenger`
- `telegram`
- `messengers`
- `kaspersky`
- `vipnet`
- `1c`
- `trim`
- `grub`
- `ksg`
- `timedate`
- `auto-update`
- `all`

### remove / uninstall

Удаляет установленный компонент или настройку, если компонент поддерживает автоматическое удаление.

```bash
sudo ./scripts/redos_workstation_setup_tool_cli.sh remove vipnet
sudo ./scripts/redos_workstation_setup_tool_cli.sh uninstall chromium-gost
```

Если компонент не поддерживает автоматическое удаление, скрипт покажет сообщение и завершится.

### doctor

Выполняет базовую проверку окружения.

```bash
sudo ./scripts/redos_workstation_setup_tool_cli.sh doctor
```

### interactive

Запускает интерактивный workstation-сценарий с последовательной установкой и настройкой компонентов.

```bash
sudo ./scripts/redos_workstation_setup_tool_cli.sh interactive
```

## Полезные опции

- `-y`, `--yes`
  - не задаёт вопросы подтверждения
- `--dry-run`
  - показывает, что будет сделано, но не вносит изменений
- `--verbose`
  - включает подробный вывод
- `--workdir PATH`
  - переопределяет рабочую директорию (по умолчанию `/home/inst`)
- `--variant VALUE`
  - выбирает вариант установки, используется для `vipnet` (`client` или `dp`)
- `--no-color`
  - отключает цветной вывод
- `--force`
  - зарезервировано для будущих сценариев
- `--json`
  - JSON-формат вывода для `check-os`

## Примеры

Установить базовую систему:

```bash
sudo ./scripts/redos_workstation_setup_tool_cli.sh install base
```

Обновить систему:

```bash
sudo ./scripts/redos_workstation_setup_tool_cli.sh install update-system
```

Установить ViPNet Client:

```bash
sudo ./scripts/redos_workstation_setup_tool_cli.sh install vipnet --variant client
```

Установить ViPNet + Деловая почта:

```bash
sudo ./scripts/redos_workstation_setup_tool_cli.sh install vipnet --variant dp
```

Проверка плана без изменений:

```bash
sudo ./scripts/redos_workstation_setup_tool_cli.sh --dry-run install base
```

Удалить компонент:

```bash
sudo ./scripts/redos_workstation_setup_tool_cli.sh remove vipnet
```

Запустить CLI в интерактивном режиме:

```bash
sudo ./scripts/redos_workstation_setup_tool_cli.sh interactive
```

## Рекомендации

- `list --compatible` удобно использовать перед `install all`.
- `--dry-run` помогает проверить структуру команд без риска.
- `--variant` применим только для `vipnet`.
- `--json` полезен для автоматизированной проверки совместимости.
