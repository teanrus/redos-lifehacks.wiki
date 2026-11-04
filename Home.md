# 📘 Энциклопедия к репозиторию РЕД ОС Lifehacks

![Logo](https://github.com/teanrus/redos-lifehacks/blob/main/assets/Lifehacks-Wiki-logo.png?raw=true)

[![License](https://img.shields.io/badge/license-MIT-blue?style=for-the-badge)](/LICENSE)
[![РЕД ОС](https://img.shields.io/badge/РЕД%20ОС-7.3%20|%208.0-red?style=for-the-badge&logo=linux)](https://redos.red-soft.ru/)
[![GitHub Releases](https://img.shields.io/github/downloads/teanrus/redos-lifehacks/total?style=for-the-badge&logo=github)](https://github.com/teanrus/redos-lifehacks/releases)
[![Stars](https://img.shields.io/github/stars/teanrus/redos-lifehacks?style=for-the-badge)](https://github.com/teanrus/redos-lifehacks/stargazers)

## 🎯 Назначение Wiki

Эта Wiki — **энциклопедическое дополнение** к основному репозиторию. Она объясняет:

- 📖 **Что означают** ключевые термины и понятия
- 🔍 **Как работают** скрипты и настройки из redos-lifehacks
- 🧩 **Почему выбраны** те или иные методы и параметры
- 💡 **Что происходит** при выполнении команд

> 📌 **Готовые скрипты и инструкции по применению** ищите в репозитории: [redos-lifehacks](https://github.com/teanrus/redos-lifehacks)

---

## 📚 Разделы Wiki

### 🖥 Установка и начальная настройка

Статьи, поясняющие скрипты и разделы основного репозитория:

- [[Установка РЕД ОС|Installation]] — пояснения к процессу установки: разметка диска, выбор ПО, загрузчик
- [[Настройка рабочего стола|Desktop]] — что меняется в скриптах настройки рабочего стола, какие параметры GNOME/MATE затронуты
- [[Настройка времени|Time-Configuration]] — часовые пояса, NTP-синхронизация, timedatectl
- [[Загрузка с USB|USB-Boot]] — создание загрузочных носителей, UEFI vs Legacy, dd и Ventoy

### 🌐 Сеть

Пояснения к сетевым скриптам redos-lifehacks:

- [[Настройка прокси|Proxy-Setup]] — переменные окружения `http_proxy`, системный прокси, исключения
- [[Статический IP|Static-IP]] — NetworkManager, nmcli, отличие от DHCP
- [[Настройка VPN|VPN-Setup]] — типы VPN в РЕД ОС (OpenVPN, IPSec), профили NM
- [[Настройка Wi-Fi|WiFi-Setup]] — nmcli, wpa_supplicant, точки доступа
- [[Синхронизация через rsync|RSync-Sync]] — ключи rsync (`-a`, `-v`, `--delete`), режимы работы

### ⚡ Оптимизация

Объяснение принципов, которые применяют скрипты оптимизации:

- [[Ускорение DNF|DNF-Optimization]] — `max_parallel_downloads`, `fastestmirror`, кэш, delta-rpm
- [[Оптимизация SSD|SSD-Optimization]] — TRIM, discard, `nofail`, планировщики ввода-вывода
- [[Управление swap и памятью|Swap-Memory-Management]] — swappiness, zram, vm.vfs_cache_pressure
- [[Ускорение загрузки|Boot-Optimization]] — systemd-analyze, отключение служб, таймауты GRUB

### 🔒 Безопасность

Пояснения к скриптам безопасности redos-lifehacks:

- [[Аудит безопасности|Security-Audit]] — что проверяют скрипты, какие политики затрагиваются
- [[Шифрование|Encryption]] — LUKS, dm-crypt, ключи шифрования
- [[Настройка firewall|Firewall-Setup]] — firewalld, зоны, сервисы, порты
- [[Политики паролей|Password-Policies]] — pam_pwquality, aging, сложность, история паролей

### 🖨 Периферия

Как работают скрипты настройки оборудования:

- [[Настройка принтеров (CUPS)|Printer-CUPS-Setup]] — CUPS, драйверы PPD, очереди, сетевая печать
- [[Сканеры штрих-кодов|Barcode-Scanners]] — HID-режим, настройка, эмуляция клавиатуры
- [[Смарт-карты|Smart-Cards]] — Рутокен, ГОСТ, pcscd, КриптоПро CSP
- [[RFID устройства|RFID-Devices]] — принципы работы, интеграция с системой

### 🔧 Устранение неполадок

Диагностика проблем, которые решают скрипты redos-lifehacks:

- [[Проблемы со звуком|Audio-Troubleshooting]] — PulseAudio, PipeWire, alsamixer, профили вывода
- [[Проблемы с графикой|Graphics-Troubleshooting]] — драйверы, xrandr, Wayland vs X11
- [[Проблемы с сетью|Network-Troubleshooting]] — ping, nmcli, journalctl, resolvectl
- [[Проблемы с принтерами|Printer-Troubleshooting]] — lpstat, cupsctl, логи CUPS
- [[Миграция данных|Data-Migration]] — rsync, cp -a, права, владельцы, символические ссылки

### 📊 Мониторинг

Пояснения к инструментам диагностики из redos-lifehacks:

- [[Здоровье системы|System-Health-Monitoring]] — uptime, нагрузка, SMART, temperature sensors
- [[Анализ логов|Log-Analysis]] — journald, journalctl, логи DNF, auth.log
- [[Проверка совместимости оборудования|Hardware-Compatibility-Check]] — lspci, lsusb, lshw, inxi

### 🤖 Скрипты redos-lifehacks: как это работает

Контекст и объяснения к конкретным скриптам репозитория:

#### Setup — Базовая настройка

- [[Базовая настройка АРМ|Base-Setup]] — **что делает скрипт**: отключение SELinux (enforcing→permissive), оптимизация DNF, настройка SSH, настройка firewall, оптимизация для SSD

#### Install — Установка ПО

- [[Установка 1С|Install-1C]] — **как работает скрипт**: установка зависимостей, клиент/сервер 1С, PostgreSQL, HASP-драйверы
- [[Установка КриптоПро|Install-CryptoPro]] — **принципы работы**: КриптоПро CSP, Рутокен ЭЦП, ГОСТ-библиотеки, лицензии
- [[Установка мессенджеров|Install-Messengers]] — **что устанавливает**: Telegram, Среда, MAX, VK, Wine-зависимости
- [[Установка ViPNet|Install-ViPNet]] — **механизм работы**: ViPNet Client, автозапуск через systemd, импорт конфигураций
- [[Workstation-Setup-CLI|CLI для workstation setup]] — **полная инструкция**: `check-os`, `list`, `install`, `remove`, `interactive`, `dry-run`, `--variant`, `--workdir`

#### Utils — Обслуживание

- [[Очистка системы|Cleanup]] — **что удаляет скрипт**: кэш DNF, кэш браузеров, старые ядра, логи, корзина; **что безопасно** и почему

#### Инструменты

- [[Проверка обновлений|Update-Checker]] — dnf check-update, cron, уведомления
- [[Анализ диска|Disk-Usage-Analyzer]] — du, ncdu, df, поиск больших файлов
- [[Информация о системе|System-Info]] — uname, hostnamectl, lsb_release, inxi

### 📋 Версии РЕД ОС

- [[Сравнение версий 7.x и 8.x|Versions-Comparison]] — ядро, рабочие столы, пакеты, безопасность, сроки поддержки, миграция

---

## 🔍 Как пользоваться Wiki

1. **Запустили скрипт из redos-lifehacks?** → Откройте соответствующую статью Wiki, чтобы понять, что именно он изменил в системе
2. **Хотите разобраться в параметре?** → В статьях объясняются ключи команд и параметры конфигурации
3. **Столкнулись с проблемой?** → Раздел «Устранение неполадок» поможет диагностировать проблему вручную

---

## 🤝 Участие в проекте

Wiki — это **энциклопедическое дополнение**, а не дубликат скриптов. Мы принимаем:

- ✅ Статьи, объясняющие **как работают** скрипты redos-lifehacks
- ✅ Разборы параметров команд с примерами
- ✅ Пояснения к системным настройкам и сервисам
- ✅ Исправления и дополнения к существующим статьям

📌 **Требования к контенту:**

1. Объясняйте **почему** и **как**, а не только **что**
2. Приводите примеры команд с пояснением каждого параметра
3. Указывайте ссылки на документацию (man, официальная документация РЕД ОС)
4. Тестируйте на РЕД ОС 7.3+/8+

👉 [Внести свой вклад](https://github.com/teanrus/redos-lifehacks/pulls)

---

## 📄 Лицензия

Проект распространяется под лицензией, указанной в репозитории. Подробности: [LICENSE](https://github.com/teanrus/redos-lifehacks/blob/main/LICENSE)

---

## 🔗 Полезные ссылки

- 🌐 [Репозиторий redos-lifehacks](https://github.com/teanrus/redos-lifehacks) — скрипты и готовые решения
- 📘 [Официальная документация РЕД ОС](https://redos.red-soft.ru/base/)
- 🐛 [Сообщить об ошибке в Wiki](https://github.com/teanrus/redos-lifehacks/issues)
- 💬 [Обсуждения](https://github.com/teanrus/redos-lifehacks/discussions)
