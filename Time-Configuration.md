# 🕐 Настройка времени и часовых поясов

[![License](https://img.shields.io/badge/license-MIT-blue?style=for-the-badge)](/LICENSE)
[![РЕД ОС](https://img.shields.io/badge/РЕД%20ОС-7.3%20|%208.0-red?style=for-the-badge&logo=linux)](https://redos.red-soft.ru/)
[![GitHub Releases](https://img.shields.io/github/downloads/teanrus/redos-lifehacks/total?style=for-the-badge&logo=github)](https://github.com/teanrus/redos-lifehacks/releases)
[![Stars](https://img.shields.io/github/stars/teanrus/redos-lifehacks?style=for-the-badge)](https://github.com/teanrus/redos-lifehacks/stargazers)

> Пояснение принципов работы системного времени, NTP-синхронизации и часовых поясов в РЕД ОС.
> Скрипт автоматизации ищите в репозитории: [timezone-setup.md](https://github.com/teanrus/redos-lifehacks/blob/main/docs/installation/timezone-setup.md)

---

## 📋 Содержание

- [Системное время и часовые пояса](#системное-время-и-часовые-пояса) — timedatectl, tzdata, выбор пояса
- [NTP-синхронизация](#ntp-синхронизация) — протокол NTP, стратумы, chrony vs timesyncd
- [Настройка chrony](#настройка-chrony) — конфигурация, параметры, проверка
- [Аппаратные часы (RTC)](#аппаратные-часы-rtc) — UTC vs локальное время, dual-boot с Windows
- [Множественные часовые пояса](#множественные-часовые-пояса) — переменная TZ, отображение времени
- [Диагностика проблем](#диагностика-проблем) — расхождение времени, ошибки NTP, логи
- [Полезные команды](#полезные-команды) — справочник

---

## 🌍 Системное время и часовые пояса

### Два уровня времени в Linux

В Linux существуют **два независимых источника** времени:

| Источник | Где хранится | Назначение |
| :------ | :----------- | :----------- |
| **Системное время** | Ядро Linux (счётчик с момента загрузки) | Используется всеми приложениями, определяется при загрузке из RTC |
| **Аппаратное время (RTC)** | Микросхема на материнской плате (CMOS) | Хранит время при выключенном питании (от батарейки) |

При загрузке системы ядро читает RTC → устанавливает системное время. Далее системное время корректируется через NTP и **не зависит** от RTC.

### timedatectl

**timedatectl** — утилита systemd для управления временем и часовыми поясами. Заменяет ручное редактирование `/etc/localtime` и `/etc/adjtime`.

```bash
timedatectl status
```

Пример вывода:

```txt
               Local time: Ср 2026-04-08 15:30:00 MSK
           Universal time: Ср 2026-04-08 12:30:00 UTC
                 RTC time: Ср 2026-04-08 12:30:00
                Time zone: Europe/Moscow (MSK, +0300)
System clock synchronized: yes
              NTP service: active
          RTC in local TZ: no
```

| Поле | Значение |
| :------ | :----------- |
| `Local time` | Текущее локальное время (с учётом часового пояса) |
| `Universal time` | UTC (всемирное координированное время) |
| `RTC time` | Время аппаратных часов |
| `Time zone` | Текущий часовой пояс |
| `System clock synchronized` | Синхронизировано ли системное время с NTP |
| `NTP service` | Активна ли NTP-синхронизация |
| `RTC in local TZ` | Хранит ли RTC локальное время (`no` = UTC, `yes` = локальное) |

### Часовые пояса (tzdata)

Часовые пояса хранятся в базе **tzdata** (IANA Time Zone Database). Файлы находятся в `/usr/share/zoneinfo/`.

```bash
timedatectl list-timezones              # Все пояса
timedatectl list-timezones | grep Europe  # Европейские
timedatectl list-timezones | grep Asia    # Азиатские
```

### Установка часового пояса

```bash
sudo timedatectl set-timezone Europe/Moscow
```

**Что происходит:**

1. Создаётся символическая ссылка: `/etc/localtime` → `/usr/share/zoneinfo/Europe/Moscow`
2. Ядро и libc используют этот файл для преобразования UTC → локальное время
3. Все приложения автоматически получают новый часовой пояс

### Российские часовые пояса

| Пояс | UTC | Город |
| :------ | :------ | :----------- |
| `Europe/Kaliningrad` | UTC+2 | Калининград |
| `Europe/Moscow` | UTC+3 | Москва, Санкт-Петербург |
| `Europe/Samara` | UTC+4 | Самара, Ульяновск |
| `Asia/Yekaterinburg` | UTC+5 | Екатеринбург, Челябинск |
| `Asia/Omsk` | UTC+6 | Омск |
| `Asia/Krasnoyarsk` | UTC+7 | Красноярск, Новосибирск |
| `Asia/Irkutsk` | UTC+8 | Иркутск, Улан-Удэ |
| `Asia/Yakutsk` | UTC+9 | Якутск |
| `Asia/Vladivostok` | UTC+10 | Владивосток, Хабаровск |
| `Asia/Magadan` | UTC+11 | Магадан, Сахалин |
| `Asia/Kamchatka` | UTC+12 | Петропавловск-Камчатский |

> ⚠️ **После смены пояса** перезапустите сервисы, зависящие от времени:
>
> ```bash
> sudo systemctl restart crond rsyslog
> ```

---

## ⏱️ NTP-синхронизация

### Что такое NTP

**NTP** (Network Time Protocol) — протокол синхронизации часов по сети. Работает по принципу клиент-сервер: клиент отправляет запрос → сервер отвечает временной меткой → клиент вычисляет задержку сети и корректирует часы.

### Стратумы (Stratum)

Стратум — уровень точности источника времени:

| Стратум | Описание | Пример |
| :------ | :----------- | :----------- |
| **Stratum 0** | Эталонные часы (атомные, GPS, радиочасы) | GPS-приёмник, атомные часы |
| **Stratum 1** | Серверы, напрямую подключённые к Stratum 0 | `ntp1.vniiftri.ru` |
| **Stratum 2** | Серверы, синхронизирующиеся со Stratum 1 | Корпоративные NTP-серверы |
| **Stratum 3+** | Каскадная синхронизация | Домашние компьютеры |

> 💡 Чем **меньше** стратум — тем **точнее** источник. Клиент всегда предпочитает сервер с меньшим стратумом.

### Chrony vs systemd-timesyncd

| Параметр | chrony | systemd-timesyncd |
| :------ | :----------- | :----------- |
| **Точность** | Высокая (адаптивная коррекция, учёт задержки сети) | Базовая (простая синхронизация) |
| **Режим работы** | Клиент + сервер (может обслуживать другие ПК) | Только клиент |
| **Офлайн-режим** | Корректирует скорость часов даже без сети | Работает только при подключении |
| **Использование** | Серверы, рабочие станции, изолированные сети | Десктопы с постоянным интернетом |
| **Пакет** | `chrony` | Встроен в systemd |

> 💡 **Chrony рекомендуется** для РЕД ОС — точнее, надёжнее, работает в изолированных сетях.

---

## ⚙️ Настройка chrony

### Установка и включение

```bash
sudo dnf install chrony -y
sudo systemctl enable --now chronyd    # Запуск + автозапуск
sudo systemctl status chronyd
```

### Конфигурация `/etc/chrony.conf`

```ini
# Серверы ВНИИФТРИ (Stratum-1, Россия)
server ntp1.vniiftri.ru iburst
server ntp2.vniiftri.ru iburst
server ntp21.vniiftri.ru iburst

# Резервные
server ntp3.vniiftri.ru iburst
server ntp.ix.ru iburst

# Резкая коррекция при большом смещении
makestep 1.0 3

# Файл дрейфа аппаратных часов
driftfile /var/lib/chrony/drift

# Логи
logdir /var/log/chrony
```

### Разбор параметров

| Параметр | Значение |
| :------ | :----------- |
| `server ntp1.vniiftri.ru iburst` | Сервер NTP. `iburst` — при запуске отправить 8 пакетов подряд вместо 1 (быстрая первичная синхронизация) |
| `makestep 1.0 3` | Если смещение > 1 секунды — **резко** скорректировать время (не плавно). Действует только для первых 3 обновлений |
| `driftfile /var/lib/chrony/drift` | Файл для хранения данных о «дрейфе» аппаратных часов (как быстро они убегают) |
| `local stratum 10` | (опционально) Работать как NTP-сервер для локальной сети, даже без интернета |

### Серверы времени России (ВНИИФТРИ)

| Сервер | Расположение | Стратум | Примечание |
| :------ | :----------- | :------ | :----------- |
| `ntp1.vniiftri.ru` | Менделеево | 1 | Основной |
| `ntp2.vniiftri.ru` | Менделеево | 1 | Резервный |
| `ntp21.vniiftri.ru` | Сибирь | 1 | Для восточных регионов |
| `ntp3.vniiftri.ru` | — | 1 | Резервный |
| `ntp.ix.ru` | MSK-IX | 2 | Точка обмена трафиком |

### Альтернативные серверы

| Сервер | Описание |
| :------ | :----------- |
| `0.ru.pool.ntp.org` — `3.ru.pool.ntp.org` | Международный пул NTP (Россия) |
| `ntp1.niiftri.irkutsk.ru` | Иркутск (для восточных регионов) |

### Проверка синхронизации

```bash
# Текущий статус (смещение, стратум, источник)
chronyc tracking

# Источники времени и их статус
chronyc sources -v

# Статистика по источникам (задержка, дрейф)
chronyc sourcestats -v

# Ручная принудительная синхронизация
sudo chronyc -a makestep
```

### Расшифровка `chronyc sources -v`

```txt
210 Number of sources = 3

  .-- Source mode  '^' = server, '=' = peer, '#' = local clock
 / .- Source state '*' = current best, '+' = combined, '-' = not combined
| /             '?' = unreachable, 'x' = time may be in error, '~' = time too variable
||                                                 .- xxxx [ yyyy ] +/- zzzz
||      Reachability register (octal) -.           |  xxxx = adjusted offset,
||      Log2(Polling interval) --.      |          |  yyyy = measured offset,
||                                \     |          |  zzzz = estimated error.
||                                 |    |           \
MS Name/IP address         Stratum Poll Reach LastRx Last sample
===============================================================================
^* ntp1.vniiftri.ru              1   6   377    12   +15us[  +23us] +/-  8ms
^+ ntp2.vniiftri.ru              1   6   377    15   +18us[  +26us] +/- 10ms
^? ntp3.vniiftri.ru              1   6    17    45   +42us[  +50us] +/- 15ms
```

| Столбец | Значение |
| :------ | :----------- |
| `^*` | `^` = сервер, `*` = текущий лучший источник |
| `^+` | `+` = хороший источник, используется в комбинации |
| `^?` | `?` = недоступен (нет ответа) |
| `Stratum` | Уровень точности источника (1 = эталон) |
| `Poll` | Интервал опроса (2^6 = 64 секунды) |
| `Reach` | Регистр достижимости (восьмеричный, 377 = 8/8 успешных) |
| `Last sample` | Последнее измеренное смещение (+/- погрешность) |

---

## 🔋 Аппаратные часы (RTC)

### UTC vs локальное время

Linux по умолчанию хранит время в RTC в **UTC**. Это удобно: при смене часового пояса RTC не нужно менять.

Windows по умолчанию хранит в RTC **локальное время**. При двойной загрузке возникает рассинхронизация.

### Настройка RTC

```bash
# RTC в UTC (рекомендуется для Linux-only)
sudo timedatectl set-local-rtc 0

# RTC в локальном времени (для dual-boot с Windows)
sudo timedatectl set-local-rtc 1

# Проверка
timedatectl status | grep "RTC in local TZ"
```

### Синхронизация системного и аппаратного времени

```bash
sudo hwclock --systohc    # Системное → RTC (записать в CMOS)
sudo hwclock --hctosys    # RTC → системное (прочитать из CMOS)
sudo hwclock --show       # Показать текущее время RTC
```

### Dual-boot: Windows + Linux

**Проблема:** Linux считает RTC = UTC, Windows = локальное время. После загрузки Windows время «убегает» на несколько часов.

**Решение 1** — заставить Windows использовать UTC:

Реестр Windows:

- Путь: `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\TimeZoneInformation`
- Создать DWORD: `RealTimeIsUniversal = 1`

**Решение 2** — заставить Linux использовать локальное время:

```bash
sudo timedatectl set-local-rtc 1
```

> ⚠️ Решение 1 предпочтительнее — UTC в RTC это стандарт Linux.

---

## 🌐 Множественные часовые пояса

### Переменная окружения TZ

Переменная `TZ` переопределяет часовой пояс **только для текущей команды**:

```bash
TZ=Europe/Moscow date           # Время в Москве
TZ=Asia/Yekaterinburg date      # Время в Екатеринбурге
TZ=America/New_York date        # Время в Нью-Йорке
```

### Скрипт для отображения нескольких поясов

```bash
for tz in Europe/Moscow Asia/Yekaterinburg Asia/Vladivostok America/New_York; do
    echo "$tz: $(TZ=$tz date '+%Y-%m-%d %H:%M:%S')"
done
```

### Алиасы для быстрого просмотра

```bash
# Добавить в ~/.bashrc
alias time-msk='TZ=Europe/Moscow date "+%H:%M:%S"'
alias time-ekb='TZ=Asia/Yekaterinburg date "+%H:%M:%S"'
alias time-all='for tz in Europe/Moscow Asia/Yekaterinburg Asia/Vladivostok; do echo "$tz: $(TZ=$tz date "+%H:%M:%S")"; done'
```

### Мониторинг в реальном времени

```bash
watch -n 1 'echo "Москва:   $(TZ=Europe/Moscow date "+%H:%M:%S")" && echo "Екат-г:   $(TZ=Asia/Yekaterinburg date "+%H:%M:%S")" && echo "Владик:   $(TZ=Asia/Vladivostok date "+%H:%M:%S")"'
```

---

## 🔍 Диагностика проблем

### Время сбрасывается после перезагрузки

Аппаратные часы не синхронизированы с системным временем:

```bash
sudo hwclock --systohc    # Записать текущее системное время в RTC
```

### Большое расхождение времени

```bash
# Резкая коррекция
sudo chronyc -a makestep

# Проверка источников
chronyc sources -v
```

### NTP не работает

```bash
# Проверить firewall (NTP = UDP 123)
sudo firewall-cmd --add-service=ntp --permanent
sudo firewall-cmd --reload

# Проверить доступность сервера
ping ntp1.vniiftri.ru

# Проверить ответ NTP-сервера
chronyc sources -v
```

### Проверка логов

```bash
# Логи chronyd
journalctl -u chronyd --since "1 hour ago"

# Логи systemd-timesyncd
journalctl -u systemd-timesyncd
```

### Скрипт диагностики

```bash
#!/bin/bash
echo "=== Диагностика времени ==="

echo -e "\n1. Системное время:"
date
timedatectl status | grep -E "Time zone|Local time|Universal time|RTC|NTP"

echo -e "\n2. Аппаратное время (RTC):"
sudo hwclock --show 2>/dev/null || echo "  Не удалось прочитать RTC"

echo -e "\n3. Статус NTP:"
chronyc tracking | grep -E "Reference time|Stratum|Leap status"

echo -e "\n4. Источники времени:"
chronyc sources -v

echo -e "\n5. Конфигурационные файлы:"
[ -f /etc/chrony.conf ] && echo "  ✓ /etc/chrony.conf существует"
echo "  Часовой пояс: $(cat /etc/localtime)"
```

---

## ⚡ Полезные команды

| Команда | Описание |
| :------ | :----------- |
| `timedatectl status` | Текущий статус времени (пояс, NTP, RTC) |
| `timedatectl list-timezones` | Список всех часовых поясов |
| `timedatectl set-timezone <zona>` | Установить часовой пояс |
| `timedatectl set-ntp true` | Включить NTP-синхронизацию |
| `timedatectl set-local-rtc 0` | RTC в UTC (рекомендуется) |
| `chronyc tracking` | Статус NTP-синхронизации (смещение, стратум) |
| `chronyc sources -v` | Источники времени и их статус |
| `chronyc sourcestats -v` | Статистика по источникам (дрейф, задержка) |
| `sudo chronyc -a makestep` | Принудительная синхронизация |
| `sudo hwclock --systohc` | Записать системное время в RTC |
| `sudo hwclock --hctosys` | Прочитать время из RTC в систему |
| `TZ=Europe/Moscow date` | Показать время в конкретном поясе |

---

## 🔗 Полезные ссылки

- 🌐 [Репозиторий redos-lifehacks: timezone-setup](https://github.com/teanrus/redos-lifehacks/blob/main/docs/installation/timezone-setup.md) — скрипт и руководства
- 📘 [Официальная документация РЕД ОС](https://redos.red-soft.ru/base/)
- ⏱️ [ВНИИФТРИ NTP](https://www.vniiftri.ru/)
- 📖 [IANA Time Zone Database](https://www.iana.org/time-zones)
- 📖 [Chrony Documentation](https://chrony-project.org/)

---

## 📋 Требования

| Параметр | Значение |
| :------ | :----------- |
| **ОС** | РЕД ОС 7.3 / 8.0 |
| **Архитектура** | x86_64 |
| **Права** | root (sudo) для настройки chrony и RTC |
| **Сеть** | требуется для NTP-синхронизации (UDP 123) |
