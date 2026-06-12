# 🖥️ Настройка рабочего стола

[![License](https://img.shields.io/badge/license-MIT-blue?style=for-the-badge)](/LICENSE)
[![РЕД ОС](https://img.shields.io/badge/РЕД%20ОС-7.3%20|%208.0-red?style=for-the-badge&logo=linux)](https://redos.red-soft.ru/)
[![GitHub Releases](https://img.shields.io/github/downloads/teanrus/redos-lifehacks/total?style=for-the-badge&logo=github)](https://github.com/teanrus/redos-lifehacks/releases)
[![Stars](https://img.shields.io/github/stars/teanrus/redos-lifehacks?style=for-the-badge)](https://github.com/teanrus/redos-lifehacks/stargazers)

> Полное руководство по настройке рабочего окружения РЕД ОС: многомониторность, автодополнение, SSHFS, кастомизация и продуктивность

---

## 📋 Содержание

1. [[Настройка рабочего окружения|Environment-Setup]] — переключение столов, автозапуск, панель задач, горячие клавиши
2. [[Настройка многомониторной конфигурации|Multi-Monitor]] — xrandr, autorandr, HiDPI, ориентация
3. [[Настройка автодополнения в терминале|Bash-Completion]] — bash-completion, Zsh, TShell, menu-complete, автоподсказки
4. [[Автомонтирование SSHFS|Automount-SSHFS]] — удалённые файловые системы, fstab, systemd, SSH-ключи

---

## 🖥️ Настройка рабочего окружения

### Быстрое переключение между рабочими столами

```bash
# Для MATE: переключение между рабочими столами
gsettings set org.mate.Marco.global-keybindings switch-to-workspace-left '<Left>'
gsettings set org.mate.Marco.global-keybindings switch-to-workspace-right '<Right>'
```

> 💡 **Совет:** Используйте `Super` (клавиша Windows) + стрелки — это быстрее, чем тянуться к мышке.

### Автоматический запуск приложений при входе

```bash
# Создайте файл автозапуска
mkdir -p ~/.config/autostart
nano ~/.config/autostart/myapp.desktop
```

```ini
[Desktop Entry]
Type=Application
Name=Мой терминал
Exec=mate-terminal
Hidden=false
NoDisplay=false
X-GNOME-Autostart-enabled=true
```

> 💡 **Совет:** Не перегружайте автозагрузку — оставьте только самое необходимое (мессенджер, терминал, монитор ресурсов).

### Кастомизация панели задач

**Добавление апплетов на панель (MATE):**

- ПКМ по панели → «Добавить на панель» → выбирайте нужные апплеты
- Рекомендуемые: «Монитор системы», «Погода», «Буфер обмена»

> 💡 **Совет:** Апплет «Монитор системы» покажет загрузку CPU/RAM прямо на панели — сразу видно, что тормозит систему.

### Горячие клавиши для запуска приложений

```bash
# Для MATE
gsettings set org.mate.SettingsDaemon.plugins.media-keys custom-keybindings "['/org/mate/settings-daemon/plugins/media-keys/custom-keybindings/custom0/']"
gsettings set org.mate.settings-daemon.plugins.media-keys.custom-keybinding:/org/mate/settings-daemon/plugins/media-keys/custom-keybindings/custom0/ name 'Терминал'
gsettings set org.mate.settings-daemon.plugins.media-keys.custom-keybinding:/org/mate/settings-daemon/plugins/media-keys/custom-keybindings/custom0/ command 'mate-terminal'
gsettings set org.mate.settings-daemon.plugins.media-keys.custom-keybinding:/org/mate/settings-daemon/plugins/media-keys/custom-keybindings/custom0/ binding '<Primary><Alt>t'
```

**Полезные сочетания:**

- `Super + t` — терминал
- `Super + f` — файловый менеджер
- `Super + b` — браузер
- `Super + p` — менеджер задач (htop)

### Настройка тем и внешнего вида

```bash
# Установка дополнительных тем
sudo dnf install mate-themes

# Выбор темы через терминал (MATE)
gsettings set org.mate.interface gtk-theme 'Menta'
gsettings set org.mate.interface icon-theme 'mate'
```

> 💡 **Совет:** Тёмные темы снижают нагрузку на глаза при длительной работе. Попробуйте `Arc-Dark` или `Adwaita-dark`.

### Быстрый доступ к часто используемым папкам

```bash
# Для Caja (MATE) — добавьте в ~/.gtk-bookmarks
echo "file:///home/$USER/Проекты" >> ~/.gtk-bookmarks
echo "file:///home/$USER/Документы/Важное" >> ~/.gtk-bookmarks
```

> 💡 **Совет:** Добавьте сетевые папки и общие ресурсы команды — экономите время на навигации.

### Настройка уведомлений

```bash
# Для MATE — отключение уведомлений о подключении устройств
gsettings set org.mate.notification-daemon sound-enabled false

# Настройка времени отображения
gsettings set org.mate.notification-daemon popup-timeout 3000
```

### Использование dconf-editor для тонкой настройки

```bash
# Установка графического редактора настроек
sudo dnf install dconf-editor
```

> ⚠️ **Совет:** `dconf-editor` позволяет найти и изменить практически любую настройку системы. Будьте осторожны — неправильные изменения могут повлиять на стабильность.

### Настройка буфера обмена

```bash
# Установка ClipIt
sudo dnf install clipit
```

После установки запустите из меню и настройте горячую клавишу (например, `Ctrl+Alt+H`) для вызова истории буфера.

> 💡 **Совет:** Настройте хранение до 50 элементов и включите «игнорировать пароли» для безопасности.

### Создание собственных скриптов в PATH

```bash
# Создать папку для персональных скриптов
mkdir -p ~/bin
echo 'export PATH="$HOME/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

**Пример полезного скрипта** (`~/bin/sysinfo`):

```bash
#!/bin/bash
echo "=== Информация о системе ==="
echo "ОС: $(cat /etc/redos-release)"
echo "Ядро: $(uname -r)"
echo "RAM: $(free -h | awk '/^Mem:/{print $3 "/" $2}')"
echo "Диск: $(df -h / | awk 'NR==2{print $3 "/" $2 " (" $5 " использовано)"}')"
```

```bash
chmod +x ~/bin/sysinfo
```

Теперь запустите `sysinfo` из терминала для быстрого просмотра информации о системе.

📖 **Подробная инструкция:** [[Настройка рабочего окружения|Environment-Setup]]

---

## 🖥️ Настройка многомониторной конфигурации

### Определение подключённых мониторов

```bash
# Список всех видеовыходов и их статусов
xrandr

# Подробная информация о мониторах
xrandr --query

# Для Wayland (если используется)
wlr-randr
```

### Базовая настройка двух мониторов

```bash
# Расширение рабочего стола (второй монитор справа)
xrandr --output HDMI-1 --auto --right-of eDP-1

# Клонирование (одинаковое изображение)
xrandr --output HDMI-1 --auto --same-as eDP-1

# Второй монитор слева
xrandr --output DP-1 --auto --left-of eDP-1

# Второй монитор сверху
xrandr --output DP-1 --auto --above eDP-1
```

### Настройка разрешения и частоты обновления

```bash
# Установка конкретного разрешения
xrandr --output HDMI-1 --mode 1920x1080 --rate 60

# Масштабирование (для 4K мониторов)
xrandr --output HDMI-1 --scale 2x2
```

### Сохранение конфигурации через autorandr

```bash
# Установка autorandr
sudo dnf install autorandr

# Сохранение текущей конфигурации
autorandr --save home

# Сохранение другой конфигурации
autorandr --save office

# Автоматическое применение
autorandr --change
```

> 💡 **Совет:** `autorandr` автоматически определяет подключённые мониторы и применяет сохранённую конфигурацию.

### Настройка HiDPI (масштабирование)

```bash
# Масштабирование для 4K монитора
xrandr --output HDMI-1 --scale 2x2 --mode 3840x2160

# Для GTK приложений
gsettings set org.gnome.desktop.interface scaling-factor 2

# Для Qt приложений
export QT_SCALE_FACTOR=2
```

### Настройка ориентации монитора

```bash
# Поворот на 90 градусов (портретный режим)
xrandr --output DP-1 --rotate left

# Поворот на 180 градусов
xrandr --output DP-1 --rotate inverted

# Поворот на 270 градусов
xrandr --output DP-1 --rotate right
```

> 💡 **Совет:** Портретная ориентация удобна для чтения кода, документов и работы с терминалом.

### Решение типичных проблем

**Монитор не определяется:**

```bash
# Принудительное определение
xrandr --output HDMI-1 --auto

# Проверка кабелей и подключений
dmesg | grep -i drm

# Перезапуск X-сервера (осторожно!)
sudo systemctl restart display-manager
```

**Мерцание экрана:**

```bash
# Отключение энергосбережения для монитора
xrandr --output HDMI-1 --set "Broadcast RGB" "Full"

# Фиксация частоты обновления
xrandr --output HDMI-1 --mode 1920x1080 --rate 60
```

**Неправильное разрешение:**

```bash
# Создание пользовательского режима
cvt 2560 1440 60
xrandr --newmode "2560x1440_60.00" 312.25 2560 2752 3024 3488 1440 1443 1448 1493 -hsync +vsync
xrandr --addmode HDMI-1 "2560x1440_60.00"
xrandr --output HDMI-1 --mode "2560x1440_60.00"
```

### Графическая настройка мониторов

| Окружение | Команда |
|-----------|---------|
| **MATE** | `mate-display-properties` |
| **Cinnamon** | `cinnamon-settings display` |
| **GNOME** | `gnome-control-center display` |

📖 **Подробная инструкция:** [[Настройка многомониторной конфигурации|Multi-Monitor]]

---

## ⌨️ Настройка автодополнения в терминале

### Базовое автодополнение в Bash

```bash
# Установить пакет bash-completion
sudo dnf install bash-completion -y
```

Добавьте в `~/.bashrc` (если еще нет):

```bash
# enable bash completion in interactive shells
if ! shopt -oq posix; then
  if [ -f /usr/share/bash-completion/bash_completion ]; then
    . /usr/share/bash-completion/bash_completion
  elif [ -f /etc/bash_completion ]; then
    . /etc/bash_completion
  fi
fi
```

```bash
# Применить изменения
source ~/.bashrc
```

### Продвинутое автодополнение в Zsh

```bash
# Установка Zsh
sudo dnf install zsh -y

# Установка Oh My Zsh
sh -c "$(curl -fsSL https://raw.github.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

В `~/.zshrc` убедитесь, что есть эти строки:

```bash
# Включение автодополнения
autoload -U compinit
compinit

# Дополнительные настройки
zstyle ':completion:*' menu select
zstyle ':completion:*' list-colors ${(s.:.)LS_COLORS}
```

### Меню-дополнение (циклический перебор)

Создайте или отредактируйте `~/.inputrc`:

```bash
# Menu-complete: цикличный перебор вариантов при каждом Tab
TAB: menu-complete

# Shift+Tab - обратный перебор
"\e[Z": menu-complete-backward

# Показывать все варианты перед началом перебора
set show-all-if-ambiguous on

# Нечувствительное к регистру дополнение
set completion-ignore-case on
```

```bash
# Применить настройки
bind -f ~/.inputrc
```

### Автоподсказки как в Fish

```bash
# Клонируем репозиторий
git clone https://github.com/zsh-users/zsh-autosuggestions ~/.zsh/zsh-autosuggestions

# Добавляем в .zshrc
echo "source ~/.zsh/zsh-autosuggestions/zsh-autosuggestions.zsh" >> ~/.zshrc

# Перезагружаем
source ~/.zshrc
```

**Настройка в `~/.zshrc`:**

```bash
# Цвет подсказки (серый по умолчанию)
ZSH_AUTOSUGGEST_HIGHLIGHT_STYLE="fg=#808080"

# Стратегия: сначала история, потом дополнение
ZSH_AUTOSUGGEST_STRATEGY=(history completion)
```

### TShell — умное автодополнение с описаниями

```bash
# Установка TShell
git clone https://github.com/ainthacker/TShell.git
cd TShell
echo "source $(pwd)/terminal.zsh" >> ~/.zshrc
source ~/.zshrc
```

**Что умеет TShell:**

```bash
# Для nmap
nmap -[TAB]
# Покажет: -sS:TCP SYN scan, -sU:UDP scan, -O:OS detection

# Для Docker
docker run -[TAB]
# Покажет: -d:detached mode, -p:publish ports, -v:bind mount volume

# Для Git
git commit -[TAB]
# Покажет: -m:commit message, -a:stage all changes, --amend:modify last commit
```

### Создание своих правил автодополнения

Для Bash создайте файл `~/.bash_completion.d/myapp`:

```bash
_myapp_completion() {
  local cur=${COMP_WORDS[COMP_CWORD]}
  COMPREPLY=( $(compgen -W "start stop restart status" -- "$cur") )
}
complete -F _myapp_completion myapp
```

Для Zsh создайте файл `~/.zsh/completions/_myapp`:

```bash
#compdef myapp
local -a commands
commands=(
  'start:Start the application'
  'stop:Stop the application'
  'restart:Restart the application'
  'status:Show application status'
)
_describe 'command' commands
```

📖 **Подробная инструкция:** [[Настройка автодополнения в терминале|Bash-Completion]]

---

## 🗂️ Автомонтирование SSHFS папок при входе

### Установка SSHFS

```bash
# Установка пакетов
sudo dnf install sshfs fuse

# Проверка версии
sshfs --version
```

### Базовое монтирование

```bash
# Создание точки монтирования
mkdir -p ~/mnt/remote

# Монтирование удалённой папки
sshfs user@192.168.1.100:/remote/path ~/mnt/remote

# Монтирование с указанием порта
sshfs -p 2222 user@192.168.1.100:/remote/path ~/mnt/remote

# Размонтирование
fusermount -u ~/mnt/remote
```

### Автомонтирование через /etc/fstab

```bash
# Создание точки монтирования
sudo mkdir -p /mnt/sshfs/remote

# Добавление записи в /etc/fstab
echo 'user@192.168.1.100:/remote/path /mnt/sshfs/remote fuse.sshfs _netdev,auto,user,identityfile=/home/user/.ssh/id_rsa,allow_other 0 0' | sudo tee -a /etc/fstab

# Монтирование всех записей из fstab
sudo mount -a
```

**Параметры монтирования:**

| Параметр | Описание |
|----------|----------|
| `_netdev` | Указывает, что это сетевое устройство |
| `auto` | Монтировать при `mount -a` |
| `user` | Разрешить обычному пользователю монтировать |
| `identityfile` | Путь к SSH-ключу |
| `allow_other` | Разрешить доступ другим пользователям |

### Автомонтирование через systemd

```bash
# Создание юнит-файла
sudo tee /etc/systemd/system/sshfs-remote.mount << 'EOF'
[Unit]
Description=SSHFS mount for remote server
After=network-online.target
Wants=network-online.target

[Mount]
What=user@192.168.1.100:/remote/path
Where=/mnt/sshfs/remote
Type=fuse.sshfs
Options=_netdev,auto,identityfile=/home/user/.ssh/id_rsa,allow_other

[Install]
WantedBy=multi-user.target
EOF

# Включение и запуск
sudo systemctl enable sshfs-remote.mount
sudo systemctl start sshfs-remote.mount

# Проверка статуса
systemctl status sshfs-remote.mount
```

### Аутентификация по SSH-ключам

```bash
# Генерация ключа (если нет)
ssh-keygen -t ed25519 -f ~/.ssh/id_rsa_sshfs -C "sshfs-mount"

# Копирование ключа на сервер
ssh-copy-id -i ~/.ssh/id_rsa_sshfs.pub user@192.168.1.100

# Проверка подключения
ssh -i ~/.ssh/id_rsa_sshfs user@192.168.1.100
```

### Диагностика и проблемы

```bash
# Проверка монтирования
mount | grep sshfs
df -h | grep sshfs

# Просмотр логов
journalctl -u sshfs-remote.mount -f

# Тестирование подключения
ssh -v user@192.168.1.100

# Проверка FUSE
lsmod | grep fuse
```

**Частые ошибки:**

| Ошибка | Решение |
|--------|---------|
| `Permission denied` | Проверьте права на SSH-ключ (chmod 600) |
| `Connection refused` | Проверьте доступность сервера и порт SSH |
| `fuse: device not found` | Установите `fuse` и загрузите модуль `modprobe fuse` |
| `mount: wrong fs type` | Проверьте установку пакета `sshfs` |

### Полезные команды

| Команда | Описание |
|---------|----------|
| `sshfs host:/path /mnt/point` | Смонтировать удалённую папку |
| `fusermount -u /mnt/point` | Размонтировать SSHFS |
| `mount \| grep sshfs` | Показать смонтированные SSHFS |
| `sshfs -o reconnect host:/path /mnt` | Автоматическое переподключение |
| `sshfs -o cache_timeout=300 host:/path /mnt` | Кэширование на 5 минут |

### Автоматическая настройка скриптом

```bash
# Скачать и выполнить скрипт
curl -sL https://github.com/teanrus/redos-lifehacks/releases/latest/download/automount-sshfs.sh | sudo bash

# Или скачать и запустить вручную
wget https://github.com/teanrus/redos-lifehacks/releases/latest/download/automount-sshfs.sh
chmod +x automount-sshfs.sh
sudo ./automount-sshfs.sh
```

📖 **Подробная инструкция:** [[Автомонтирование SSHFS|Automount-SSHFS]]

---

## 🎯 Полезные горячие клавиши MATE

| Комбинация | Действие |
|------------|----------|
| `Super + d` | Показать рабочий стол |
| `Super + l` | Заблокировать экран |
| `Super + t` | Открыть терминал |
| `Super + f` | Открыть файловый менеджер |
| `Super + Tab` | Переключение окон |
| `Alt + F2` | Запустить программу |
| `Ctrl + Alt + Del` | Диспетчер задач |
| `PrintScreen` | Скриншот экрана |

---

## 📋 Чек-лист настройки рабочего стола

- [ ] Настроить горячие клавиши для запуска приложений
- [ ] Добавить апплеты на панель задач
- [ ] Настроить автозапуск необходимых программ
- [ ] Установить и настроить bash-completion
- [ ] Настроить menu-complete для циклического перебора
- [ ] Установить менеджер буфера обмена (ClipIt)
- [ ] Создать персональные скрипты в ~/bin
- [ ] Настроить многомониторность (если есть)
- [ ] Настроить автомонтирование SSHFS (если нужно)
- [ ] Выбрать тему оформления

---

## 🔗 Полезные ссылки

- 🌐 [Официальный сайт РЕД ОС](https://redos.red-soft.ru/)
- 📚 [База знаний РЕД ОС](https://redos.red-soft.ru/base/)
- 🖥️ [Документация xrandr](https://www.x.org/archive/X11/protocols/proto/xrandr.txt)
- 🗂️ [SSHFS на GitHub](https://github.com/libfuse/sshfs)
- ⌨️ [Oh My Zsh](https://ohmyz.sh/)
- 🎨 [Темы MATE](https://github.com/mate-desktop/mate-themes)

---

## 📋 Требования и совместимость

| Параметр | Значение |
|----------|----------|
| **ОС** | РЕД ОС 7.3 / 8.0 |
| **Окружение** | MATE, Cinnamon |
| **Сервер** | X11 (xrandr), Wayland (wlr-randr) |
| **Утилиты** | `gsettings`, `dconf-editor`, `xrandr`, `sshfs`, `autorandr` |
| **Совместимость** | ✅ РЕД ОС 7.x, ✅ РЕД ОС 8.x |

> [!note]
> В РЕД ОС 8.x с Wayland по умолчанию утилита `xrandr` может не работать — используйте `wlr-randr` или переключитесь на X11. Большинство команд используют `gsettings` и совместимы с MATE/Cinnamon.
