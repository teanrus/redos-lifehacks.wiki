# 📦 Установка и первоначальная настройка

> Полное руководство по установке РЕД ОС, настройке офисных пакетов, принтеров, сканеров и синхронизации времени

---

## 📋 Содержание

1. [[Первые шаги после установки|First-Steps]] — обновление, репозитории, кодеки, драйверы, ПО
2. [[Установка РЕД ОС с USB|USB-Install]] — создание загрузочной флешки, разметка диска, установка
3. [[Установка офисных пакетов|Office-Setup]] — Р7-Офис, LibreOffice, МойОфис
4. [[Настройка принтера через CUPS|Printer-CUPS-Setup]] — установка, драйверы, сетевые принтеры
5. [[Подключение сканера|Scanner-Setup]] — SANE, simple-scan, xsane, сетевое сканирование
6. [[Настройка времени и часовых поясов|Timezone-Setup]] — NTP, chrony, RTC, множественные пояса

---

## 🚀 Быстрый старт

### Этапы установки и настройки

```mermaid
graph LR
    A[Скачивание ISO] --> B[Создание USB]
    B --> C[Установка системы]
    C --> D[Первые шаги]
    D --> E[Установка ПО]
    E --> F[Настройка периферии]
```

1. **Скачивание образа** — загрузите актуальную версию РЕД ОС
2. **Создание загрузочного USB** — используйте Ventoy, Rufus или Etcher
3. **Установка системы** — разметка диска, настройка пользователя
4. **Первые шаги** — обновление, репозитории, кодеки, драйверы
5. **Установка ПО** — офисные пакеты, браузеры, мессенджеры
6. **Настройка периферии** — принтеры, сканеры, время

---

## 💾 Установка РЕД ОС с USB

### Рекомендуемые инструменты для создания загрузочной флешки

| Инструмент | ОС | Особенности |
|------------|-----|-------------|
| **Ventoy** | Windows, Linux | Мультизагрузка, несколько ISO на одной флешке |
| **Rufus** | Windows | Простой интерфейс, DD-образ |
| **Etcher** | Windows, macOS, Linux | Автоматическая проверка записи |
| **dd** | Linux | Консольная утилита, для опытных |

### Рекомендуемая разметка диска

| Точка монтирования | Размер | Файловая система |
|--------------------|--------|------------------|
| `/boot/efi` | 512 MB | FAT32 (для UEFI) |
| `/boot` | 1 GB | ext4 |
| `/` | 50-100 GB | ext4 |
| `/home` | Остальное | ext4 |
| `swap` | = RAM (или 4-8 GB) | swap |

> 💡 **Совет:** Для SSD используйте опции `noatime,discard` при монтировании.

### Вход в Boot Menu

| Производитель | Клавиша |
|---------------|---------|
| ASUS | F8, Esc |
| Acer | F12, F9 |
| Dell | F12 |
| HP | F9, Esc |
| Lenovo | F12, Fn+F12 |
| MSI | F11 |
| Gigabyte | F12 |

📖 **Подробная инструкция:** [[Установка РЕД ОС с USB|USB-Install]]

---

## 🔄 Первые шаги после установки

### 1. Обновление системы

```bash
# Обновить информацию о репозиториях
sudo dnf check-update

# Установить все доступные обновления
sudo dnf upgrade --refresh

# Очистить кэш
sudo dnf clean all
```

### 2. Настройка репозиториев

```bash
# Проверить подключённые репозитории
dnf repolist

# Включить все репозитории
sudo dnf config-manager --set-enabled "*"

# Проверить доступные репозитории
dnf repolist --all
```

### 3. Установка кодеков и драйверов

```bash
# Мультимедиа кодеки
sudo dnf install ffmpeg gstreamer1-plugins-base gstreamer1-plugins-good \
gstreamer1-plugins-bad-free gstreamer1-plugins-ugly-free

# Драйверы устройств
sudo dnf install cups cups-filters
sudo dnf install sane-backends sane-backends-drivers-scanners
sudo dnf install linux-firmware
sudo dnf install mesa-dri-drivers mesa-vulkan-drivers
```

### 4. Оптимизация DNF

```bash
# Ускорение загрузки пакетов
echo "max_parallel_downloads=10" | sudo tee -a /etc/dnf/dnf.conf
echo "fastestmirror=True" | sudo tee -a /etc/dnf/dnf.conf
echo "deltarpm=True" | sudo tee -a /etc/dnf/dnf.conf
```

### 5. Установка необходимого ПО

```bash
# Офисные приложения
sudo dnf install -y r7-release
sudo dnf install -y r7-office

# Браузеры
sudo dnf install firefox
sudo dnf install -y yandex-browser-release
sudo dnf install yandex-browser-stable

# Утилиты
sudo dnf install vim git curl wget htop neofetch
```

📖 **Подробная инструкция:** [[Первые шаги после установки|First-Steps]]

---

## 📦 Установка офисных пакетов

### Сравнение офисных пакетов

| Критерий | LibreOffice | Р7-Офис | МойОфис |
|----------|-------------|---------|---------|
| **Лицензия** | Бесплатно (GPL) | Коммерческая | Бесплатно (дом) / Коммерческая |
| **Форматы MS Office** | ⭐⭐ Хорошо | ⭐⭐⭐ Отлично | ⭐⭐ Хорошо |
| **СКЗИ/КриптоПро** | ❌ | ❌ | ✅ |
| **Совместная работа** | ⚠️ Требует настройки | ✅ | ✅ |
| **Сертификация ФСТЭК** | ❌ | ✅ | ✅ |
| **В реестре отечественного ПО** | ❌ | ✅ | ✅ |

### Установка Р7-Офис

```bash
# Добавить репозиторий
sudo dnf install -y r7-release

# Обновить кэш
sudo dnf makecache

# Установить
sudo dnf install -y r7-office
```

### Установка LibreOffice

```bash
# LibreOffice обычно предустановлен
sudo dnf install libreoffice
```

### Установка МойОфис

```bash
# Скачать RPM-пакет с официального сайта
wget https://myoffice.ru/products/download/desktop/

# Установить
sudo dnf install -y ./myoffice-documents-desktop*.rpm
```

### Автоматическая установка через скрипт

```bash
# Одной командой
curl -sL https://github.com/teanrus/redos-lifehacks/releases/latest/download/install-office.sh | sudo bash

# Или вручную
wget https://github.com/teanrus/redos-lifehacks/releases/latest/download/install-office.sh
chmod +x install-office.sh
sudo ./install-office.sh
```

📖 **Подробная инструкция:** [[Установка офисных пакетов|Office-Setup]]

---

## 🖨️ Настройка принтера через CUPS

### Установка и запуск CUPS

```bash
# Установка пакетов
sudo dnf install cups cups-client cups-filters

# Включение и запуск службы
sudo systemctl enable cups
sudo systemctl start cups

# Проверка статуса
systemctl status cups
```

### Веб-интерфейс управления

Откройте в браузере: `http://localhost:631`

Для доступа из сети:

```bash
sudo cupsctl --remote-any
sudo systemctl restart cups

# Добавить пользователя в группу lpadmin
sudo usermod -aG lpadmin $USER
```

### Установка драйверов для популярных брендов

```bash
# HP (HPLIP)
sudo dnf install hplip hplip-gui

# Canon
sudo dnf install canon-cups-drivers

# Epson
sudo dnf install epson-escpr-driver

# Brother
sudo dnf install brother-cups-drivers
```

### Добавление принтера через командную строку

```bash
# Поиск доступных принтеров
lpinfo -v

# Добавление локального USB-принтера
sudo lpadmin -p HP_LaserJet -E -v usb://HP/LaserJet%20Pro%20M404?serial=PHCB123456 -m driverless

# Установка принтера по умолчанию
sudo lpoptions -d HP_LaserJet

# Проверка очереди
lpstat -p
```

### Сетевой принтер

```bash
# По IP (IPP)
sudo lpadmin -p NetworkPrinter -E -v ipp://192.168.1.100/ipp/print -m driverless

# По протоколу AppSocket (порт 9100)
sudo lpadmin -p SocketPrinter -E -v socket://192.168.1.100:9100 -m driverless
```

📖 **Подробная инструкция:** [[Настройка принтера через CUPS|Printer-CUPS-Setup]]

---

## 📷 Подключение сканера

### Установка SANE и утилит

```bash
# Установка SANE и зависимостей
sudo dnf install sane-backends sane-frontends xsane simple-scan

# Проверка версии SANE
scanimage -V
```

### Проверка обнаружения сканера

```bash
# Список обнаруженных сканеров
scanimage -L

# Подробная информация
sane-find-scanner

# Проверка прав доступа к USB
ls -l /dev/bus/usb/
```

### Настройка прав доступа

```bash
# Добавление пользователя в группу scanner
sudo usermod -aG scanner $USER

# Для USB-сканеров — добавление в группу lp
sudo usermod -aG lp $USER

# Проверка групп
groups $USER
```

> ⚠️ **Важно:** После добавления в группу нужно выйти из системы и зайти заново.

### Сканирование через командную строку

```bash
# Базовое сканирование в PNG
scanimage --format=png > scan.png

# Сканирование с разрешением 300 dpi
scanimage --format=png --resolution 300 > scan_300dpi.png

# Сканирование нескольких страниц с автоподатчиком
scanimage --format=tiff --batch=page_%03d.tiff --source "ADF"
```

### Сетевое сканирование

**Сервер (ПК со сканером):**

```bash
# Разрешить сканирование из сети
sudo tee -a /etc/sane.d/saned.conf << 'EOF'
# Разрешить сканирование из локальной сети
192.168.1.0/24
EOF

# Включить службы
sudo systemctl enable saned.socket
sudo systemctl start saned.socket

# Открыть порт в firewall
sudo firewall-cmd --permanent --add-port=6566/tcp
sudo firewall-cmd --reload
```

**Клиент (другой ПК):**

```bash
# Добавить адрес сервера
sudo tee -a /etc/sane.d/net.conf << 'EOF'
192.168.1.100
EOF

# Проверка обнаружения
scanimage -L
```

📖 **Подробная инструкция:** [[Подключение сканера|Scanner-Setup]]

---

## 🕐 Настройка времени и часовых поясов

### Проверка текущих настроек

```bash
timedatectl status
```

### Установка часового пояса

```bash
# Посмотреть доступные пояса
timedatectl list-timezones | grep Europe
timedatectl list-timezones | grep Asia

# Установить часовой пояс
sudo timedatectl set-timezone Europe/Moscow        # Москва (UTC+3)
sudo timedatectl set-timezone Asia/Yekaterinburg   # Екатеринбург (UTC+5)
sudo timedatectl set-timezone Asia/Vladivostok     # Владивосток (UTC+10)
```

### Серверы времени России (ВНИИФТРИ)

| Сервер | Расположение | Примечание |
|--------|--------------|------------|
| `ntp1.vniiftri.ru` | Менделеево | Основной |
| `ntp2.vniiftri.ru` | Менделеево | Резервный |
| `ntp21.vniiftri.ru` | Сибирь | Для восточных регионов |
| `ntp3.vniiftri.ru` | — | Резервный |

### Настройка chrony

```bash
# Установка
sudo dnf install chrony -y

# Редактирование конфигурации
sudo nano /etc/chrony.conf
```

**Оптимальные настройки для России:**

```ini
# Серверы ВНИИФТРИ (Stratum-1)
server ntp1.vniiftri.ru iburst
server ntp2.vniiftri.ru iburst
server ntp21.vniiftri.ru iburst

# Резервные серверы
server ntp3.vniiftri.ru iburst
server ntp.ix.ru iburst

# Разрешить синхронизацию даже при больших смещениях
makestep 1.0 3

# Файл с данными дрейфа
driftfile /var/lib/chrony/drift
```

**Запуск и проверка:**

```bash
# Запуск и включение
sudo systemctl enable --now chronyd
sudo systemctl status chronyd

# Проверка синхронизации
chronyc tracking
chronyc sources -v
```

### Автоматическая настройка через скрипт

```bash
# Одной командой
curl -sL https://github.com/teanrus/redos-lifehacks/releases/latest/download/timedate.sh | sudo bash
```

### Работа с аппаратными часами (RTC)

```bash
# Установить RTC в UTC (рекомендуется для Linux)
sudo timedatectl set-local-rtc 0

# Синхронизация системных и аппаратных часов
sudo hwclock --systohc

# Показать аппаратное время
sudo hwclock --show
```

### Dual-boot (Windows + Linux)

Если Windows сбрасывает время:

```bash
# Способ 1: Заставить Windows использовать UTC
# В реестре Windows: HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\TimeZoneInformation
# Создать DWORD: RealTimeIsUniversal = 1

# Способ 2: Заставить Linux использовать локальное время
sudo timedatectl set-local-rtc 1
```

📖 **Подробная инструкция:** [[Настройка времени и часовых поясов|Timezone-Setup]]

---

## 🎨 Настройка внешнего вида

### Установка дополнительных шрифтов

```bash
sudo dnf install google-noto-sans-fonts google-noto-sans-cjk-fonts \
liberation-fonts dejavu-sans-fonts
```

### Улучшение рендеринга шрифтов

```bash
cat >> ~/.config/fontconfig/fonts.conf << 'EOF'
<?xml version="1.0"?>
<!DOCTYPE fontconfig SYSTEM "urn:fontconfig:fonts.dtd">
<fontconfig>
  <match target="font">
    <edit name="antialias" mode="assign"><bool>true</bool></edit>
    <edit name="hinting" mode="assign"><bool>true</bool></edit>
    <edit name="hintstyle" mode="assign"><const>hintslight</const></edit>
    <edit name="rgba" mode="assign"><const>rgb</const></edit>
    <edit name="lcdfilter" mode="assign"><const>lcddefault</const></edit>
  </match>
</fontconfig>
EOF

# Применить изменения
fc-cache -fv
```

---

## 🔒 Настройка безопасности

### Настройка брандмауэра

```bash
# Проверка статуса
sudo systemctl status firewalld

# Включение брандмауэра
sudo systemctl enable firewalld
sudo systemctl start firewalld

# Разрешить SSH
sudo firewall-cmd --permanent --add-service=ssh
sudo firewall-cmd --reload

# Просмотр правил
sudo firewall-cmd --list-all
```

### Настройка автоматических обновлений

```bash
# Установка пакета для автообновлений
sudo dnf install dnf-automatic

# Включение таймера
sudo systemctl enable --now dnf-automatic-install.timer

# Проверка статуса
sudo systemctl status dnf-automatic-install.timer
```

---

## ⚡ Оптимизация производительности

### Очистка системы

```bash
# Очистка кэша DNF
sudo dnf clean all

# Удаление ненужных зависимостей
sudo dnf autoremove

# Очистка старых ядер
sudo dnf remove $(dnf repoquery --installonly --latest-limit=-1 -q)

# Очистка журналов
sudo journalctl --vacuum-time=7d
```

### Отключение визуальных эффектов

```bash
# Отключить анимации в MATE
gsettings set org.mate.Marco.general reduced-resources true

# Отключить композитинг
gsettings set org.mate.Marco.general compositing-manager false
```

### Настройка энергопотребления (для ноутбуков)

```bash
# Установка утилит энергосбережения
sudo dnf install tlp tlp-rdw

# Включение TLP
sudo systemctl enable tlp
sudo systemctl start tlp

# Проверка статуса
sudo tlp-stat -s
```

---

## 🎯 Полезные команды

| Команда | Описание |
|---------|----------|
| `neofetch` | Информация о системе |
| `uname -r` | Версия ядра |
| `df -h` | Использование диска |
| `free -h` | Использование памяти |
| `htop` | Мониторинг ресурсов |
| `dnf list installed \| wc -l` | Количество пакетов |
| `rpm -qa --last \| head -20` | Последние установленные пакеты |

---

## 📋 Чек-лист после установки

- [ ] Обновить систему (`sudo dnf upgrade --refresh`)
- [ ] Настроить репозитории
- [ ] Установить кодеки и драйверы
- [ ] Оптимизировать DNF
- [ ] Установить офисные пакеты
- [ ] Настроить принтер (если есть)
- [ ] Настроить сканер (если есть)
- [ ] Настроить время и часовой пояс
- [ ] Включить брандмауэр
- [ ] Настроить автоматические обновления
- [ ] Установить необходимое ПО
- [ ] Создать резервную копию настроек

---

## 🔗 Полезные ссылки

- 🌐 [Официальный сайт РЕД ОС](https://redos.red-soft.ru/)
- 📚 [База знаний РЕД ОС](https://redos.red-soft.ru/base/)
- 📦 [Р7-Офис](https://r7-office.ru/)
- 🖨️ [CUPS Official Site](http://www.cups.org/)
- 📷 [SANE Project](http://www.sane-project.org/)
- ⏱️ [ВНИИФТРИ NTP](https://www.vniiftri.ru/)

---

## 📋 Требования и совместимость

| Параметр | Значение |
|----------|----------|
| **ОС** | РЕД ОС 7.3 / 8.0 |
| **Архитектура** | x86_64 |
| **Права** | root (sudo) для системных настроек |
| **Интернет** | требуется для загрузки пакетов |
| **Совместимость** | ✅ РЕД ОС 7.x, ✅ РЕД ОС 8.x |

> [!note]
> В РЕД ОС 8.x некоторые репозитории и пакеты могут отличаться. Рекомендуется проверить доступность репозиториев перед выполнением команд.
