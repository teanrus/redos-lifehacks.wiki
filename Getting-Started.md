# 🚀 Начало работы

[![License](https://img.shields.io/badge/license-MIT-blue?style=for-the-badge)](/LICENSE)
[![РЕД ОС](https://img.shields.io/badge/РЕД%20ОС-7.3%20|%208.0-red?style=for-the-badge&logo=linux)](https://redos.red-soft.ru/)
[![GitHub Releases](https://img.shields.io/github/downloads/teanrus/redos-lifehacks/total?style=for-the-badge&logo=github)](https://github.com/teanrus/redos-lifehacks/releases)
[![Stars](https://img.shields.io/github/stars/teanrus/redos-lifehacks?style=for-the-badge)](https://github.com/teanrus/redos-lifehacks/stargazers)

> Руководство по быстрой установке и базовой настройке РЕД ОС с использованием проверенных решений из проекта **RED OS Lifehacks**

---

## 📋 Системные требования

**Минимальные требования для РЕД ОС 7.3:**

| Компонент | Минимальные | Рекомендуемые |
| --- | --- | --- |
| Процессор | x86_64, 1 ГГц | x86_64, 2 ГГц и выше |
| ОЗУ | 2 ГБ | 4 ГБ и выше |
| Диск | 16 ГБ | 64 ГБ SSD |
| Сеть | Ethernet/Wi-Fi | Ethernet для установки |

---

## 📥 Этап 1: Установка РЕД ОС

### 1.1 Скачивание образа

Скачайте актуальный образ РЕД ОС с официального сайта:

- 🔗 [РЕД ОС — Загрузка](https://redos.red-soft.ru/)

### 1.2 Создание загрузочного USB

```bash
# Проверьте имя вашего USB-устройства
lsblk

# Запишите образ на USB (замените /dev/sdX на ваше устройство)
sudo dd if=redos-7.3.iso of=/dev/sdX bs=4M status=progress && sync
```

⚠️ **Внимание:** Убедитесь, что указываете правильное устройство! Данные на нём будут уничтожены.

### 1.3 Установка системы

1. Загрузитесь с USB-накопителя
2. Выберите язык и раскладку
3. Разметка диска (автоматическая или ручная)
4. Установка и создание пользователя
5. Перезагрузка

📖 **Подробная инструкция:** [[Установка РЕД ОС|Installation]]

---

## ⚡ Этап 2: Быстрая настройка системы

### 2.1 Обновление системы

Сразу после установки обновите все пакеты:

```bash
sudo dnf update -y
```

### 2.2 Автоматизированная настройка АРМ

Для комплексной настройки используйте скрипт **[redos-setup](https://github.com/teanrus/redos-setup)**:

```bash
# Клонирование репозитория
git clone https://github.com/teanrus/redos-setup.git
cd redos-setup

# Запуск скрипта настройки
sudo bash setup.sh
```

**Что выполняет скрипт:**

- ✅ Отключение SELinux (для совместимости)
- ✅ Оптимизация пакетного менеджера DNF
- ✅ Подключение репозиториев (Р7-Офис, MAX, Яндекс)
- ✅ Настройка часового пояса
- ✅ Настройка SSH
- ✅ Настройка firewall
- ✅ Оптимизация для SSD

📖 **Подробная документация:** [[Базовая настройка АРМ|Base-Setup]]

---

## 🔧 Этап 3: Популярные лайфхаки

### Ускорение DNF

Увеличьте количество параллельных загрузок:

```bash
echo "max_parallel_downloads=10" | sudo tee -a /etc/dnf/dnf.conf
```

### Отключение SELinux

Для максимальной совместимости:

```bash
sudo sed -i 's/SELINUX=enforcing/SELINUX=disabled/' /etc/selinux/config
```

> Требуется перезагрузка для применения изменений.

### Настройка TRIM для SSD

Включите автоматическую очистку SSD:

```bash
sudo systemctl enable --now fstrim.timer
```

### Монтирование удалённой папки через SSH

```bash
sshfs user@server:/remote/path /local/mount/point
```

---

## 📦 Этап 4: Установка корпоративного ПО

После базовой настройки установите необходимое ПО:

| Программное обеспечение | Скрипт | Описание |
| --- | --- | --- |
| **1С:Предприятие** | [[Установка 1С\|Install-1C]] | Клиент/сервер, PostgreSQL, HASP |
| **КриптоПро CSP** | [[Установка КриптоПро\|Install-CryptoPro]] | КриптоПро, Рутокен, ГОСТ |
| **Мессенджеры** | [[Установка мессенджеров\|Install-Messengers]] | Telegram, Среда, MAX, VK |
| **ViPNet Client** | [[Install-ViPNet|Установка ViPNet]] | VPN, автозапуск, импорт конфига |
| **Workstation CLI** | [[Workstation-Setup-CLI|CLI для workstation setup]] | CLI-интерфейс для установки, удаления и диагностики рабочих мест |

### Пример: Установка мессенджеров

```bash
cd scripts/install
sudo bash install-messengers.sh
```

---

## 🛠 Этап 5: Диагностика и мониторинг

### Проверка здоровья системы

```bash
cd tools
bash system-health.sh
```

**Проверяет:**

- Загрузку CPU и память
- Использование диска
- Статус служб
- Доступные обновления
- Температуру компонентов

📖 **Подробнее:** [[Здоровье системы|System-Health-Monitoring]]

### Анализ логов

```bash
cd tools
bash log-analyzer.sh
```

**Ищет:**

- Упавшие службы
- Ошибки безопасности
- OOM Killer
- Ошибки диска

📖 **Подробнее:** [[Анализ логов|Log-Analysis]]

---

## 📂 Структура проекта

| Раздел | Описание |
| --- | --- |
| `docs/` | Подробная документация по категориям |
| `scripts/` | Скрипты автоматизации |
| `tools/` | Диагностические утилиты |

### Документация по разделам

- 🖥️ [[Настройка рабочего стола|Desktop]] — автодополнение, многомониторность, SSHFS
- 📦 [[Установка и настройка|Installation]] — установка ПО, драйверов, времени
- 🌐 [[Сетевые настройки|Network]] — прокси, статический IP, VPN, Wi-Fi
- ⚡ [[Оптимизация|Optimization]] — ускорение DNF, SSD, swap, загрузка
- 🔒 [[Безопасность|Security]] — аудит, шифрование, firewall
- 🔧 [[Устранение неполадок|Troubleshooting]] — звук, графика, сеть, принтеры
- 🔌 [[Периферия|Peripheral]] — принтеры, сканеры, смарт-карты, RFID
- 📊 [[Мониторинг|Monitoring]] — здоровье системы, логи, совместимость

---

## 🗺 Версии РЕД ОС

Сравниваете РЕД ОС 7.x и 8.x? Ознакомьтесь с детальным сравнением:

📖 [[Сравнение версий 7.x и 8.x|Versions-Comparison]]

**Основные отличия:**

- Ядро системы
- Рабочие окружения
- Пакетная база
- Меры безопасности
- Сроки поддержки
- Руководство по миграции

---

## 🧹 Обслуживание системы

### Очистка временных файлов и кэша

```bash
cd scripts/utils
sudo bash cleanup.sh
```

**Что очищает:**

- Кэш DNF
- Кэш браузеров
- Старые ядра и конфиги
- Системные журналы
- Корзину и бэкапы

📖 **Подробнее:** [[Очистка системы|Cleanup]]

---

## 🤝 Участие в проекте

Хотите внести свой вклад? Отлично!

**Требования к контрибьюторам:**

1. ✅ Пошаговые инструкции с пояснениями
2. ✅ Обязательное тестирование на РЕД ОС 7.3
3. ✅ Примеры команд для применения

👉 [Создать Pull Request](https://github.com/teanrus/redos-lifehacks/pulls)

---

## 📄 Лицензия

Проект распространяется под лицензией, указанной в репозитории.  
📎 [LICENSE](https://github.com/teanrus/redos-lifehacks/blob/main/LICENSE)

---

## 🔗 Полезные ссылки

- 🌐 [Репозиторий на GitHub](https://github.com/teanrus/redos-lifehacks)
- 🐛 [Сообщить об ошибке](https://github.com/teanrus/redos-lifehacks/issues)
- 💬 [Обсуждения](https://github.com/teanrus/redos-lifehacks/discussions)
- 🔧 [Скрипт redos-setup](https://github.com/teanrus/redos-setup)
