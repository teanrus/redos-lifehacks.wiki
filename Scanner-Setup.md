# 📷 Подключение сканера

[![License](https://img.shields.io/badge/license-MIT-blue?style=for-the-badge)](/LICENSE)
[![РЕД ОС](https://img.shields.io/badge/РЕД%20ОС-7.3%20|%208.0-red?style=for-the-badge&logo=linux)](https://redos.red-soft.ru/)
[![GitHub Releases](https://img.shields.io/github/downloads/teanrus/redos-lifehacks/total?style=for-the-badge&logo=github)](https://github.com/teanrus/redos-lifehacks/releases)
[![Stars](https://img.shields.io/github/stars/teanrus/redos-lifehacks?style=for-the-badge)](https://github.com/teanrus/redos-lifehacks/stargazers)

> Пояснение принципов работы сканеров в РЕД ОС через систему SANE.
> Скрипты и руководства ищите в репозитории: [scanner-setup.md](https://github.com/teanrus/redos-lifehacks/blob/main/docs/installation/scanner-setup.md)

---

## 📋 Содержание

- [Система SANE](#система-sane) — архитектура, бэкенды, фронтенды
- [Установка SANE](#установка-sane) — пакеты, утилиты, проверка версии
- [Обнаружение сканера](#обнаружение-сканера) — scanimage, sane-find-scanner, lsusb
- [Настройка прав доступа](#настройка-прав-доступа) — группы scanner/lp, udev-правила
- [Сканирование из командной строки](#сканирование-из-командной-строки) — scanimage, форматы, ADF
- [Графические утилиты](#графические-утилиты) — Simple Scan, XSane
- [Сетевое сканирование](#сетевое-сканирование) — saned, порт 6566, конфигурация сервера/клиента
- [Драйверы производителей](#драйверы-производителей) — Epson, Canon, Brother, HP
- [Диагностика проблем](#диагностика-проблем) — Device busy, Invalid argument, медленное сканирование
- [Полезные команды](#полезные-команды) — справочник

---

## 📖 Система SANE

### Что такое SANE

**SANE** (Scanner Access Now Easy) — стандартный интерфейс для сканеров в Linux. Архитектура SANE состоит из трёх уровней:

| Уровень | Компонент | Назначение |
| :------ | :----------- | :----------- |
| **Фронтенд** | `simple-scan`, `xsane`, `scanimage` | Пользовательский интерфейс, выбор параметров, отображение результата |
| **Бэкенд (библиотека `libsane`)** | `dll.conf`, драйверы бэкендов | Определение модели сканера, передача команд устройству, получение данных |
| **Устройство** | USB-сканер, сетевой сканер | Физическое оборудование |

### Как работает сканирование

1. Фронтенд запрашивает список сканеров через `sane_get_devices()`
2. Библиотека `libsane` проверяет `/etc/sane.d/dll.conf` — список активных бэкендов
3. Каждый бэкенд проверяет подключённые USB-устройства по VID/PID (Vendor/Product ID)
4. При совпадении бэкенд открывает устройство и передаёт параметры сканирования
5. Сканер возвращает данные построчно → библиотека → фронтенд → файл

---

## 📦 Установка SANE

```bash
sudo dnf install sane-backends sane-frontends xsane simple-scan
scanimage -V    # Проверка версии SANE
```

| Пакет | Назначение |
| :------ | :----------- |
| `sane-backends` | Бэкенды SANE (библиотека `libsane`, драйверы, конфиги в `/etc/sane.d/`) |
| `sane-frontends` | Консольные утилиты (`scanimage`, `sane-find-scanner`) |
| `xsane` | Продвинутый графический интерфейс (настройка гаммы, контраста, пакетное сканирование) |
| `simple-scan` | Лёгкий графический интерфейс для повседневного сканирования |

> 💡 В РЕД ОС 8.x SANE обычно установлен по умолчанию.

---

## 🔍 Обнаружение сканера

### Два уровня обнаружения

```bash
# Уровень 1: SANE с загруженными драйверами
scanimage -L
# device `epkowa:usb:001:004' is a Epson Perfection V39 flatbed scanner

# Уровень 2: Низкоуровневый поиск USB-устройств (без драйверов)
sane-find-scanner
# found USB scanner (vendor=0x04b8, product=0x014b) at libusb:001:004
```

| Команда | Когда использовать |
| :------ | :----------- |
| `scanimage -L` | Сканер должен работать — проверяет, что бэкенд нашёл устройство |
| `sane-find-scanner` | `scanimage -L` не находит — проверяет физическое подключение на уровне USB |

### Проверка USB-подключения

```bash
lsusb
# Bus 001 Device 004: ID 04b8:014b Seiko Epson Corp. Perfection V39
```

| Поле | Значение |
| :------ | :----------- |
| `04b8` | VID (Vendor ID) — идентификатор производителя (Epson) |
| `014b` | PID (Product ID) — идентификатор модели (Perfection V39) |

> 💡 VID/PID нужны для настройки udev-правил и поиска бэкенда.

---

## 🔑 Настройка прав доступа

### Группы пользователя

Сканеры — USB-устройства в `/dev/bus/usb/`. По умолчанию доступны только `root`.

```bash
sudo usermod -aG scanner $USER   # Доступ к SANE-устройствам
sudo usermod -aG lp $USER        # Доступ к устройствам печати/сканирования
groups $USER                     # Проверка
```

> ⚠️ **После добавления в группу нужно перезайти в систему** (logout/login или перезагрузка).

### udev-правила

Если сканер определяется только через `sudo` — значит пользователь не имеет доступа к USB-устройству. Решение — udev-правило:

```bash
sudo tee /etc/udev/rules.d/55-libsane.rules << 'EOF'
# Epson
ATTRS{idVendor}=="04b8", ENV{libsane_matched}="yes"
# Canon
ATTRS{idVendor}=="04a9", ENV{libsane_matched}="yes"
# HP
ATTRS{idVendor}=="03f0", ENV{libsane_matched}="yes"
# Brother
ATTRS{idVendor}=="04f9", ENV{libsane_matched}="yes"
# Fujitsu
ATTRS{idVendor}=="04c5", ENV{libsane_matched}="yes"
# Samsung
ATTRS{idVendor}=="04e8", ENV{libsane_matched}="yes"

# Разрешить доступ текущему пользователю
ENV{libsane_matched}=="yes", TAG+="uaccess", TAG+="udev-acl"
EOF

# Применить правила
sudo udevadm control --reload-rules
sudo udevadm trigger
```

| Директива | Значение |
| :------ | :----------- |
| `ATTRS{idVendor}=="04b8"` | Совпадение по VID производителя (узнать через `lsusb`) |
| `ENV{libsane_matched}="yes"` | Метка для SANE-совместимых устройств |
| `TAG+="uaccess"` | Предоставить доступ активному пользователю (systemd-logind) |
| `TAG+="udev-acl"` | ACL-права для пользователя (старые системы) |

> 💡 Если вашего производителя нет в списке — узнайте VID через `lsusb` и добавьте строку.

---

## 💻 Сканирование из командной строки

### scanimage

```bash
# Базовое сканирование в PNG
scanimage --format=png > scan.png

# С указанием разрешения (DPI — dots per inch)
scanimage --format=png --resolution 300 > scan_300dpi.png

# Режим цветности
scanimage --format=png --mode Color > scan_color.png     # Цветной (по умолчанию)
scanimage --format=png --mode Gray > scan_gray.png       # Оттенки серого
scanimage --format=png --mode Lineart > scan_bw.png      # Чёрно-белый

# Источник: автоподатчик (ADF — Automatic Document Feeder)
scanimage --format=tiff --batch=page_%03d.tiff --source "ADF"

# Источник: планшет
scanimage --format=png --source "Flatbed" > scan.png
```

| Параметр | Значение |
| :------ | :----------- |
| `--format=png` | Формат вывода: `png`, `tiff`, `pnm`, `jpeg` |
| `--resolution 300` | Разрешение в DPI (150 — документы, 300 — фото, 600 — детализация) |
| `--mode` | Режим сканирования: `Color`, `Gray`, `Lineart` |
| `--batch=page_%03d.tiff` | Пакетное сканирование: `%03d` = номер с ведущими нулями (001, 002, 003) |
| `--source "ADF"` | Источник: `ADF` (автоподатчик), `Flatbed` (планшет) |

### Сканирование в PDF с OCR

```bash
# Сканирование в TIFF
scanimage --format=tiff --resolution 300 --batch=page_%03d.tiff

# Объединение в PDF (через ImageMagick)
convert page_*.tiff output.pdf

# Или через pdfsandwich с OCR (распознавание текста)
pdfsandwich page_*.tiff -o output.pdf
```

Для OCR нужен `tesseract`:

```bash
sudo dnf install tesseract tesseract-langpack-rus
```

---

## 🖥️ Графические утилиты

### Simple Scan

Простой и лёгкий интерфейс для повседневного сканирования.

**Возможности:**
- Сканирование в PDF, JPEG, PNG
- Выбор разрешения (150, 300, 600 dpi)
- Цветной / оттенки серого / чёрно-белый режим
- Обрезка и поворот страниц
- Сканирование с автоподатчика

```bash
simple-scan   # Запуск
# Или: Приложения → Графика → Простое сканирование
```

> 💡 Для документов достаточно **150–200 dpi**. Для фотографий — **300–600 dpi**.

### XSane

Продвинутый интерфейс с полной настройкой параметров.

**Возможности:**
- Точная настройка яркости, контраста, гаммы
- Предварительный просмотр области сканирования
- Пакетное сканирование
- Удаление пыли и царапин (для поддерживаемых сканеров)
- Сохранение в различных форматах
- Отправка скана по email, факсу, OCR

```bash
xsane   # Запуск
# Или: Приложения → Графика → XSane
```

> 💡 Включите **«Сохранить настройки по умолчанию»** после первой настройки — не придётся настраивать каждый раз.

---

## 🌐 Сетевое сканирование

### Архитектура

Сетевое сканирование работает через демон **`saned`** (SANE Network Daemon), который слушает порт **6566/tcp** и передаёт команды сканирования от клиентов к физическому сканеру.

```
[Клиент] → TCP 6566 → [Сервер с saned] → USB → [Сканер]
```

### Настройка сервера (ПК со сканером)

```bash
# Разрешить сканирование из локальной сети
sudo tee -a /etc/sane.d/saned.conf << 'EOF'
192.168.1.0/24
EOF

# Включить службу (systemd socket-активация)
sudo systemctl enable saned.socket
sudo systemctl start saned.socket

# Открыть порт в firewall
sudo firewall-cmd --permanent --add-port=6566/tcp
sudo firewall-cmd --reload
```

| Файл/Команда | Назначение |
| :------ | :----------- |
| `/etc/sane.d/saned.conf` | Список разрешённых IP-сетей (клиентов) |
| `saned.socket` | systemd socket — слушает порт 6566, запускает `saned` при подключении |

### Настройка клиента (другой ПК в сети)

```bash
# Добавить адрес сервера сканирования
sudo tee -a /etc/sane.d/net.conf << 'EOF'
192.168.1.100
EOF

# Проверка обнаружения
scanimage -L
# device `net:192.168.1.100:epkowa:usb:001:004' is a Epson ...
```

> 💡 Префикс `net:` в выводе `scanimage -L` означает, что сканер доступен через сеть.

---

## 🏭 Драйверы производителей

### Когда нужны проприетарные драйверы

Большинство современных сканеров работают через открытые бэкенды SANE. Но некоторые модели требуют проприетарные драйверы:

| Бренд | Драйвер | Пакет / Источник |
| :------ | :----------- | :----------- |
| **HP** | HPLIP (открытый) | `sudo dnf install hplip hplip-gui` |
| **Epson** | Image Scan! / ESCI | `iscan` + плагин, или с [сайта Epson](https://download.ebz.epson.net/dsc/search/01/search/?OSC=LX) |
| **Canon** | ScanGear MP2 | Скачать с [canon.ru/support](https://www.canon.ru/support/), установить `sudo dnf install ./scangearmp2-*.rpm` |
| **Brother** | Brother Scanner Driver | Скачать с [support.brother.com](https://support.brother.com/g/b/downloadlist.aspx), установить `brscan5-*.rpm` + `brscan-skey-*.rpm` |

### Проверка установки

```bash
# HP
hp-scan           # Тест сканирования через HPLIP
hp-setup          # Настройка устройства

# Brother
brsaneconfig5 -q  # Проверка установленных драйверов

# Epson
scanimage -L      # Проверка через SANE
```

---

## 🔍 Диагностика проблем

### Сканер не определяется

```bash
lsusb                        # Проверка физического подключения
dmesg | grep -i usb          # Логи ядра о USB-устройствах
journalctl -xe | grep sane   # Логи SANE
sane-find-scanner            # Низкоуровневый поиск
```

### Ошибка «Device busy»

Сканер уже используется другим процессом:

```bash
lsof /dev/bus/usb/*/*          # Кто использует USB-устройство
killall xsane simple-scan      # Завершить зависшие процессы
```

### Ошибка «Invalid argument»

Бэкенд не поддерживает параметры сканирования:

```bash
# Проверить активные бэкенды
cat /etc/sane.d/dll.conf | grep -v "^#" | grep -v "^$"

# Отключить неиспользуемые бэкенды
sudo nano /etc/sane.d/dll.conf
# Закомментировать лишние драйверы символом #
```

### Медленное сканирование

```bash
# Уменьшить разрешение
scanimage --resolution 150

# В XSane: Настройки → Отключить предварительный просмотр
```

---

## ⚡ Полезные команды

| Команда | Описание |
| :------ | :----------- |
| `scanimage -L` | Список обнаруженных сканеров |
| `sane-find-scanner` | Поиск сканеров на USB (низкоуровневый) |
| `scanimage --format=png > scan.png` | Сканирование в PNG |
| `simple-scan` | Запуск лёгкого графического сканера |
| `xsane` | Запуск продвинутого графического сканера |
| `hp-scan` | Сканирование через HPLIP |
| `brscan-skey` | Утилита сканирования Brother |
| `scanimage --help` | Список всех параметров сканирования |
| `ippfind` | Поиск сетевых устройств (в т.ч. МФУ с функцией сканера) |

---

## 🔗 Полезные ссылки

- 🌐 [Репозиторий redos-lifehacks: scanner-setup](https://github.com/teanrus/redos-lifehacks/blob/main/docs/installation/scanner-setup.md) — скрипты и руководства
- 📘 [Официальная документация РЕД ОС](https://redos.red-soft.ru/base/)
- 📷 [SANE Project](http://www.sane-project.org/)
- 🔧 [HPLIP Project](https://developers.hp.com/hp-linux-imaging-and-printing)
- 🔧 [Epson Download](https://download.ebz.epson.net/dsc/search/01/search/?OSC=LX)
- 🔧 [Brother Support](https://support.brother.com/g/b/downloadlist.aspx)

---

## 📋 Требования

| Параметр | Значение |
| :------ | :----------- |
| **ОС** | РЕД ОС 7.3 / 8.0 |
| **Архитектура** | x86_64 |
| **Права** | root (sudo) для установки пакетов и настройки udev |
| **Подключение** | USB, сетевое (saned, порт 6566/tcp) |
