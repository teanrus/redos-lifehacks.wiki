# 🔄 Первые шаги после установки РЕД ОС

[![License](https://img.shields.io/badge/license-MIT-blue?style=for-the-badge)](/LICENSE)
[![РЕД ОС](https://img.shields.io/badge/РЕД%20ОС-7.3%20|%208.0-red?style=for-the-badge&logo=linux)](https://redos.red-soft.ru/)
[![GitHub Releases](https://img.shields.io/github/downloads/teanrus/redos-lifehacks/total?style=for-the-badge&logo=github)](https://github.com/teanrus/redos-lifehacks/releases)
[![Stars](https://img.shields.io/github/stars/teanrus/redos-lifehacks?style=for-the-badge)](https://github.com/teanrus/redos-lifehacks/stargazers)

> Пояснение процессов первоначальной настройки системы.
> Скрипты автоматизации ищите в репозитории: [first-steps.md](https://github.com/teanrus/redos-lifehacks/blob/main/docs/installation/first-steps.md)

---

## 📋 Содержание

- [Обновление системы](#обновление-системы) — DNF, репозитории, кэш
- [Настройка репозиториев](#настройка-репозиториев) — подключение, приоритеты
- [Установка кодеков и драйверов](#установка-кодеков-и-драйверов) — ffmpeg, GStreamer, Mesa, firmware
- [Настройка внешнего вида](#настройка-внешнего-вида) — шрифты, панель, рендеринг
- [Установка необходимого ПО](#установка-необходимого-по) — офис, браузеры, утилиты
- [Настройка безопасности](#настройка-безопасности) — firewalld, автообновления
- [Оптимизация производительности](#оптимизация-производительности) — очистка, swap, TLP

---

## 🔄 Обновление системы

### Что делает `dnf upgrade --refresh`

Команда выполняет три действия:

1. **`--refresh`** — принудительно обновляет метаданные репозиториев (даже если они ещё не устарели)
2. **`upgrade`** — обновляет все установленные пакеты до последних доступных версий
3. Разрешает зависимости — устанавливает новые пакеты или удаляет устаревшие при необходимости

```bash
sudo dnf check-update       # Проверить обновления (без установки, код возврата покажет количество)
sudo dnf upgrade --refresh  # Установить все обновления
sudo dnf clean all          # Очистить кэш метаданных и загруженных пакетов
```

> 💡 **Код возврата `dnf check-update`:** 0 — нет обновлений, 100 — есть обновления, 1 — ошибка.

---

## 📦 Настройка репозиториев

### Что такое репозиторий в RPM-системах

**Репозиторий** — удалённое хранилище RPM-пакетов с метаданными (списки пакетов, зависимости, контрольные суммы). DNF загружает метаданные в `/var/cache/dnf/` и использует их для поиска и установки пакетов.

### Управление репозиториями

```bash
dnf repolist                           # Подключённые (активные) репозитории
dnf repolist --all                     # Все (включая отключённые)
sudo dnf config-manager --set-enabled "*"   # Включить все доступные
sudo dnf config-manager --disable "*"       # Отключить все
```

> ⚠️ **Включение всех репозиториев** — расширяет доступ к пакетам, но может увеличить время обновления метаданных.

---

## 🎬 Установка кодеков и драйверов

### Мультимедиа кодеки

РЕД ОС поставляется с базовым набором кодеков. Для воспроизведения всех форматов:

| Пакет | Назначение |
| :------ | :----------- |
| `ffmpeg` | Фреймворк для кодирования/декодирования аудио и видео (H.264, AAC, MP3 и др.) |
| `gstreamer1-plugins-base` | Базовые плагины GStreamer (воспроизведение MP4, AVI, MP3) |
| `gstreamer1-plugins-good` | Плагины хорошего качества (Matroska, WebM, WAV) |
| `gstreamer1-plugins-bad-free` | Дополнительные плагины (некоторые проприетарные форматы) |
| `gstreamer1-plugins-ugly-free` | Плагины с лицензионными ограничениями (MP3, MPEG) |
| `libdvdcss` | Декодирование DVD с защитой CSS |

### Драйверы устройств

| Пакет | Назначение |
| :------ | :----------- |
| `cups` | Система печати (демон cupsd, веб-интерфейс на порту 631) |
| `cups-filters` | Фильтры CUPS для преобразования форматов печати |
| `sane-backends` | Драйверы сканеров (бэкенды SANE) |
| `sane-backends-drivers-scanners` | Дополнительные драйверы для конкретных моделей сканеров |
| `linux-firmware` | Микрокоды и прошивки для оборудования (Wi-Fi, Bluetooth, GPU) |
| `mesa-dri-drivers` | Открытые OpenGL-драйверы для Intel, AMD, NVIDIA (nouveau) |
| `mesa-vulkan-drivers` | Vulkan-драйверы для GPU (для игр и 3D-приложений) |

---

## 🎨 Настройка внешнего вида

### Рендеринг шрифтов

Конфигурация в `~/.config/fontconfig/fonts.conf` управляет сглаживанием:

| Параметр | Значение | Эффект |
| :------ | :----------- | :------- |
| `antialias` | `true` | Сглаживание краёв символов (убирает «лесенку») |
| `hinting` | `true` | Подгонка контуров шрифта под пиксельную сетку |
| `hintstyle` | `hintslight` | Лёгкая подгонка (более естественный вид, рекомендуется для LCD) |
| `rgba` | `rgb` | Субпиксельный порядок (стандарт для большинства мониторов) |
| `lcdfilter` | `lcddefault` | Фильтр для LCD-дисплеев (улучшает чёткость) |

```bash
# Установка шрифтов
sudo dnf install google-noto-sans-fonts google-noto-sans-cjk-fonts \
    liberation-fonts dejavu-sans-fonts

# Применить изменения кэша шрифтов
fc-cache -fv
```

### Настройка панели MATE

Через графический интерфейс: **правый клик на панели → Добавить на панель**. Доступные апплеты:

- **Переключатель окон** — показывает открытые окна, аналог панели задач Windows
- **Показ рабочих столов** — переключение между виртуальными рабочими столами
- **Монитор системы** — загрузка CPU/RAM в реальном времени

---

## 📚 Установка необходимого ПО

### Офисные приложения

**Р7-Офис** — коммерческий пакет с поддержкой форматов MS Office и ЭЦП:

```bash
sudo dnf install -y r7-release   # Добавляет репозиторий разработчика
sudo dnf makecache               # Обновляет кэш метаданных
sudo dnf install -y r7-office    # Устанавливает пакет
```

**LibreOffice** — обычно предустановлен, открытая альтернатива:

```bash
sudo dnf install libreoffice
```

**PDF-редактор Okular** — просмотр и аннотирование PDF:

```bash
sudo dnf install okular
```

### Браузеры

| Браузер | Команда | Примечание |
| :------ | :----------- | :----------- |
| **Firefox** | `sudo dnf install firefox` | Предустановлен, в репозитории |
| **Яндекс Браузер** | `sudo dnf install -y yandex-browser-release && sudo dnf install yandex-browser-stable` | Требует подключения репозитория |
| **Chromium** | `sudo dnf install chromium` | Открытая версия Chrome |

### Мессенджеры

**Telegram** — установка из архива tar.xz:

```bash
wget https://github.com/teanrus/redos-lifehacks/releases/latest/download/tsetup.tar.xz
tar -xJf tsetup.tar.xz          # Распаковка (-x), xz (-J), файл (-f)
sudo mkdir -p /opt/telegram     # Создание директории
sudo cp -r Telegram/* /opt/telegram/  # Копирование файлов
sudo ln -sf /opt/telegram/Telegram /usr/bin/telegram  # Символическая ссылка
```

**MAX** — установка из репозитория:

```bash
# Файл репозитория /etc/yum.repos.d/max.repo:
[max]
name=MAX Desktop
baseurl=https://download.max.ru/linux/rpm/el/9/x86_64
enabled=1
gpgcheck=1
repo_gpgcheck=1        # Проверка подписи метаданных репозитория
gpgkey=https://download.max.ru/linux/rpm/public.asc
```

> 💡 **`repo_gpgcheck`** — проверяет подпись метаданных репозитория (защита от подмены пакетов).

---

## 🔒 Настройка безопасности

### Firewalld

**Firewalld** — динамический брандмауэр с зонами безопасности. Зона определяет уровень доверия к сетевому подключению.

```bash
sudo systemctl status firewalld         # Проверка статуса
sudo systemctl enable firewalld         # Включить автозапуск
sudo systemctl start firewalld          # Запустить
sudo firewall-cmd --permanent --add-service=ssh  # Разрешить SSH (постоянно)
sudo firewall-cmd --reload              # Применить правила
sudo firewall-cmd --list-all            # Текущие правила
```

| Команда | Что делает |
| :------ | :----------- |
| `--permanent` | Сохраняет правило (без — действует до перезагрузки) |
| `--add-service=ssh` | Разрешает порт 22/tcp (SSH) |
| `--reload` | Перезагружает правила без разрыва соединений |

### Автоматические обновления

**dnf-automatic** — служба автоматической установки обновлений:

```bash
sudo dnf install dnf-automatic
sudo systemctl enable --now dnf-automatic-install.timer  # Таймер установки
```

> ⚠️ **`dnf-automatic-install.timer`** — автоматически устанавливает обновления (без скачивания вручную). Для только скачивания используйте `dnf-automatic-download.timer`.

---

## ⚡ Оптимизация производительности

### Очистка системы

| Команда | Что делает |
| :------ | :----------- |
| `sudo dnf clean all` | Очищает кэш метаданных и загруженных RPM-пакетов |
| `sudo dnf autoremove` | Удаляет пакеты-сироты (установлены как зависимости, но больше не нужны) |
| `sudo dnf remove $(dnf repoquery --installonly --latest-limit=-1 -q)` | Удаляет старые ядра (параметр `--latest-limit=-1` показывает все, кроме текущего) |
| `sudo journalctl --vacuum-time=7d` | Очищает логи systemd старше 7 дней |

### Swap-файл

**Swap** — виртуальная память на диске. Используется при нехватке RAM и для гибернации.

```bash
free -h                     # Текущее использование RAM и swap
swapon --show               # Активные swap-разделы/файлы

# Создание swap-файла 4 GB
sudo fallocate -l 4G /swapfile   # Выделение места (fast, без записи)
sudo chmod 600 /swapfile         # Доступ только root (безопасность)
sudo mkswap /swapfile            # Форматирование как swap
sudo swapon /swapfile            # Активация

# Постоянное подключение (добавить в /etc/fstab)
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

### Энергосбережение (TLP)

**TLP** — демон управления питанием для ноутбуков:

```bash
sudo dnf install tlp tlp-rdw   # rdw = Radio Device Wizard (управление Wi-Fi/Bluetooth)
sudo systemctl enable --now tlp
sudo tlp-stat -s               # Статус (профиль, батарея, температура)
```

> 💡 TLP работает «из коробки» — автоматически оптимизирует CPU, GPU, диск, USB. Дополнительная настройка не требуется.

---

## 🎯 Полезные команды для мониторинга

| Команда | Что показывает |
| :------ | :----------- |
| `neofetch` | Информация о системе (ОС, ядро, CPU, GPU, RAM, DE) |
| `uname -r` | Версия ядра |
| `dnf list installed \| wc -l` | Количество установленных пакетов |
| `rpm -qa --last \| head -20` | 20 последних установленных пакетов |
| `df -h` | Использование дисков |
| `free -h` | Использование RAM и swap |
| `htop` | Мониторинг процессов в реальном времени |

---

## 🔗 Полезные ссылки

- 🌐 [Репозиторий redos-lifehacks: first-steps](https://github.com/teanrus/redos-lifehacks/blob/main/docs/installation/first-steps.md) — скрипты и руководства
- 📘 [Официальная документация РЕД ОС](https://redos.red-soft.ru/base/)
- 📦 [Р7-Офис](https://r7-office.ru/)
- 💬 [MAX Мессенджер](https://max.ru/)

---

## 📋 Требования

| Параметр | Значение |
| :------ | :----------- |
| **ОС** | РЕД ОС 7.3 / 8.0 |
| **Архитектура** | x86_64 |
| **Права** | root (sudo) для установки пакетов и настройки системы |
| **Интернет** | требуется для загрузки пакетов и обновлений |
