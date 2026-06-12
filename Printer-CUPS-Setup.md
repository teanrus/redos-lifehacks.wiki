# 🖨️ Настройка принтера через CUPS

[![License](https://img.shields.io/badge/license-MIT-blue?style=for-the-badge)](/LICENSE)
[![РЕД ОС](https://img.shields.io/badge/РЕД%20ОС-7.3%20|%208.0-red?style=for-the-badge&logo=linux)](https://redos.red-soft.ru/)
[![GitHub Releases](https://img.shields.io/github/downloads/teanrus/redos-lifehacks/total?style=for-the-badge&logo=github)](https://github.com/teanrus/redos-lifehacks/releases)
[![Stars](https://img.shields.io/github/stars/teanrus/redos-lifehacks?style=for-the-badge)](https://github.com/teanrus/redos-lifehacks/stargazers)

> Пояснение принципов работы системы печати CUPS в РЕД ОС.
> Скрипты и руководства ищите в репозитории: [printer-setup.md](https://github.com/teanrus/redos-lifehacks/blob/main/docs/installation/printer-setup.md)

---

## 📋 Содержание

- [Установка и запуск CUPS](#установка-и-запуск-cups) — пакеты, служба, статус
- [Веб-интерфейс управления](#веб-интерфейс-управления) — порт 631, удалённый доступ, lpadmin
- [Добавление принтера](#добавление-принтера) — lpadmin, USB, driverless
- [Установка драйверов](#установка-драйверов) — HP, Canon, Epson, Brother
- [Настройка сетевого принтера](#настройка-сетевого-принтера) — IPP, AppSocket
- [Диагностика и логи](#диагностика-и-логи) — error_log, lpq, тестовая печать
- [Полезные команды](#полезные-команды) — справочник

---

## 🛠️ Установка и запуск CUPS

### Что такое CUPS

**CUPS** (Common UNIX Printing System) — стандартная система печати в Linux. Работает как **демон** (`cupsd`), который:

1. Принимает задания на печать от приложений через сокет `/var/run/cups/cups.sock`
2. Преобразует документы через **фильтры** (`cups-filters`) в формат, понятный принтеру
3. Отправляет данные на устройство (USB, сеть, параллельный порт)
4. Управляет очередью заданий

Веб-интерфейс доступен на `http://localhost:631` — порт **631** (IANA-стандарт для IPP).

### Установка

```bash
sudo dnf install cups cups-client cups-filters
sudo systemctl enable cups    # Автозапуск при загрузке
sudo systemctl start cups     # Запуск демона
systemctl status cups         # Проверка статуса
```

| Пакет | Назначение |
| :------ | :----------- |
| `cups` | Основной демон печати (`cupsd`), конфиги, веб-интерфейс |
| `cups-client` | CLI-утилиты (`lp`, `lpstat`, `lpq`, `cancel`, `lpadmin`) |
| `cups-filters` | Фильтры для преобразования форматов (PDF → PCL/PostScript) |

> 💡 В РЕД ОС 8.x CUPS обычно установлен по умолчанию.

---

## 🌐 Веб-интерфейс управления

Откройте `http://localhost:631` — полноценная панель управления: добавление принтеров, настройка параметров, просмотр очереди, тестовая печать.

### Удалённый доступ

По умолчанию веб-интерфейс доступен только локально. Для доступа с других компьютеров:

```bash
sudo cupsctl --remote-any        # Разрешить доступ из любой сети
sudo systemctl restart cups      # Перезапуск демона
```

> ⚠️ **Безопасность:** `--remote-any` открывает доступ всем IP. Для ограничения по сети отредактируйте `/etc/cups/cupsd.conf` вручную (директива `Allow`).

### Группа lpadmin

Для управления принтерами через веб-интерфейс нужны права администратора печати:

```bash
sudo usermod -aG lpadmin $USER
```

> 💡 **`-aG`** — добавить (`-a`) в группу (`-G`), не удаляя из остальных групп. После выполнения нужно **перезайти в систему**.

---

## 🖨️ Добавление принтера

### Команда lpadmin

```bash
sudo lpadmin -p HP_LaserJet -E -v usb://HP/LaserJet%20Pro%20M404?serial=PHCB123456 -m driverless
```

| Ключ | Значение |
| :------ | :----------- |
| `-p HP_LaserJet` | Имя принтера (уникальное, без пробелов) |
| `-E` | Включить принтер — принимать задания и печатать |
| `-v usb://...` | URI устройства (протокол://производитель/модель?serial=...) |
| `-m driverless` | Использовать IPP/driverless (без проприетарного драйвера) |

### Установка принтера по умолчанию

```bash
sudo lpoptions -d HP_LaserJet   # -d = default
lpstat -p                       # Проверить очередь (p = printers)
```

---

## 📦 Установка драйверов

### Driverless (IPP Everywhere)

Современные принтеры поддерживают протокол **IPP Everywhere** — печать без установки драйверов. CUPS автоматически определяет принтер и использует универсальный драйвер.

```bash
ippfind          # Поиск IPP-принтеров в сети
lpinfo -m        # Список доступных драйверов (PPD)
```

> 💡 Если `ippfind` находит принтер — проприетарный драйвер не нужен.

### Проприетарные драйверы

Для принтеров без IPP-поддержки (старые модели):

| Бренд | Пакет | Примечание |
| :------ | :----------- | :----------- |
| **HP** | `hplip`, `hplip-gui` | HPLIP — открытые драйверы HP (LaserJet, DeskJet) |
| **Canon** | `canon-cups-drivers` | Драйверы CAPT для Canon |
| **Epson** | `epson-escpr-driver` | ESC/P-R — язык принтеров Epson |
| **Brother** | `brother-cups-drivers` | Драйверы Brother для CUPS |

---

## 🌍 Настройка сетевого принтера

### Протоколы сетевой печати

| Протокол | URI | Порт | Описание |
| :------ | :----------- | :------ | :----------- |
| **IPP** | `ipp://IP/ipp/print` | 631 | Современный стандарт (HTTPS-вариант: `ipps://`) |
| **AppSocket** | `socket://IP:9100` | 9100 | Прямая TCP-печать (JetDirect, HP-совместимый) |
| **LPD** | `lpd://IP/queue` | 515 | Устаревший (Line Printer Daemon) |

### Добавление сетевого принтера

```bash
# По IP через IPP (рекомендуется)
sudo lpadmin -p NetworkPrinter -E -v ipp://192.168.1.100/ipp/print -m driverless

# По AppSocket (порт 9100)
sudo lpadmin -p SocketPrinter -E -v socket://192.168.1.100:9100 -m driverless

# Проверка доступности
ping 192.168.1.100
```

> 💡 **IPP предпочтительнее AppSocket** — поддерживает двустороннюю связь (статус, уровень тонера, ошибки).

### Поиск сетевых принтеров

```bash
nmap -p 9100,631 192.168.1.0/24   # Сканирование портов печати
ippfind                            # Обнаружение IPP-принтеров (mDNS/DNS-SD)
```

---

## 🔍 Диагностика и логи

### Лог-файлы CUPS

```bash
sudo tail -f /var/log/cups/error_log     # Ошибки в реальном времени
```

| Файл | Содержимое |
| :------ | :----------- |
| `/var/log/cups/error_log` | Ошибки и предупреждения CUPS |
| `/var/log/cups/access_log` | Запросы к веб-интерфейсу и API |
| `/var/log/cups/page_log` | Информация о каждой напечатанной странице |

### Включение отладочного логирования

```bash
sudo cupsctl LogLevel=debug    # Максимальный уровень логов
sudo systemctl restart cups    # Перезапуск для применения
```

> ⚠️ **Не забудьте вернуть** `LogLevel=info` после диагностики — debug-логи быстро растут.

### Управление очередью

| Команда | Действие |
| :------ | :----------- |
| `lpstat -t` | Полный статус (принтеры, очереди, задания) |
| `lpq` | Текущая очередь печати (номер задания, размер) |
| `cancel -a` | Отмена всех заданий |
| `cancel <job-id>` | Отмена конкретного задания |
| `lpadmin -x <printer>` | Удаление принтера |
| `cupsdisable <printer>` | Временная остановка принтера |
| `cupsenable <printer>` | Включение принтера |

### Тестовая печать

```bash
lp -d HP_LaserJet /usr/share/cups/data/default.pdf
```

### Быстрый сброс очереди

```bash
cancel -a && sudo systemctl restart cups
```

### Очистка спулера (если принтер «завис»)

```bash
sudo rm -rf /var/spool/cups/*   # Удаление всех заданий из очереди
sudo systemctl restart cups
```

> ⚠️ **Осторожно:** удаляет все текущие задания печати без возможности восстановления.

---

## ⚡ Полезные команды

| Команда | Описание |
| :------ | :----------- |
| `lpstat -t` | Полный статус системы печати |
| `lpoptions -l` | Параметры и возможности текущего принтера |
| `cancel <job-id>` | Отмена задания печати |
| `lpadmin -x <printer>` | Удаление принтера |
| `cupsdisable <printer>` | Временная остановка принтера |
| `cupsenable <printer>` | Включение принтера |
| `lpinfo -m` | Список доступных драйверов (PPD) |
| `lpinfo -v` | Список обнаруженных устройств печати |
| `lp -d <printer> file` | Печать файла на указанный принтер |
| `ippfind` | Поиск IPP-принтеров в сети |

---

## 🔗 Полезные ссылки

- 🌐 [Репозиторий redos-lifehacks: printer-setup](https://github.com/teanrus/redos-lifehacks/blob/main/docs/installation/printer-setup.md) — скрипты и руководства
- 📘 [Официальная документация РЕД ОС](https://redos.red-soft.ru/base/)
- 🖨️ [CUPS Official Site](http://www.cups.org/)
- 💻 [[Настройка принтера в РЕД ОС через SSH|CUPS-SSH]]
- 📦 [HPLIP Project](https://developers.hp.com/hp-linux-imaging-and-printing)

---

## 📋 Требования

| Параметр | Значение |
| :------ | :----------- |
| **ОС** | РЕД ОС 7.3 / 8.0 |
| **Архитектура** | x86_64 |
| **Права** | root (sudo) для установки и настройки принтеров |
| **Сеть** | требуется для сетевых принтеров |
