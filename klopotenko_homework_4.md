# Домашнє завдання №4. Пакети, сервіси та журнали

**ПІБ:** Klopotenko Vladyslav  
**Файл:** `klopotenko_homework_4.md`

---

## Завдання 1. Менеджери пакетів

### 1. Оновлення списку пакетів у системі

```bash
sudo apt update
```

### 2. Встановлення утиліти `tree`

```bash
sudo apt install tree -y
```

> Якщо `tree` уже встановлений, система повідомить, що пакет має найновішу версію.

### 3. Перевірка встановлення пакета та виведення версії

```bash
tree --version
```

Очікуваний результат:

```bash
tree v2.1.0 (c) 1996 - 2022 by Steve Baker, Thomas Moore, Francesc Rocher, Kyosuke Tokoro
```

Додаткова перевірка через менеджер пакетів:

```bash
dpkg -l | grep tree
```

### 4. Видалення встановленого пакета

```bash
sudo apt remove tree -y
```

Додаткова перевірка після видалення:

```bash
tree --version
```

Очікуваний результат:

```bash
Command 'tree' not found
```

---

## Завдання 2. Керування сервісами через `systemctl`

Для виконання завдання використовується сервіс `ssh`.

### 1. Перевірка статусу сервісу

```bash
systemctl status ssh
```

### 2. Зупинка сервісу

```bash
sudo systemctl stop ssh
```

### 3. Перевірка, що сервіс не активний

```bash
systemctl status ssh
```

Або коротко:

```bash
systemctl is-active ssh
```

Очікуваний результат:

```bash
inactive
```

### 4. Запуск сервісу знову

```bash
sudo systemctl start ssh
```

### 5. Перевірка статусу після запуску

```bash
systemctl status ssh
```

Або коротко:

```bash
systemctl is-active ssh
```

Очікуваний результат:

```bash
active
```

### 6. Додавання сервісу в автозавантаження

```bash
sudo systemctl enable ssh
```

### 7. Перевірка автозавантаження

```bash
systemctl is-enabled ssh
```

Очікуваний результат:

```bash
enabled
```

---

## Завдання 3. Робота з логами

### 1. Перехід у директорію `/var/log`

```bash
cd /var/log
```

### 2. Виведення останніх 10 рядків файлу `syslog`

```bash
sudo tail -n 10 syslog
```

> Якщо у системі немає файлу `syslog`, можна використати файл `messages`:

```bash
sudo tail -n 10 messages
```

### 3. Перегляд тільки помилок через `journalctl`

```bash
sudo journalctl -p err
```

Щоб переглянути помилки з поточного завантаження системи:

```bash
sudo journalctl -p err -b
```

### 4. Пошук записів про сервіс `ssh`

```bash
sudo journalctl -u ssh
```

Пошук записів тільки з поточного завантаження:

```bash
sudo journalctl -u ssh -b
```

Перегляд останніх записів про запуск або зупинку сервісу:

```bash
sudo journalctl -u ssh -n 20
```

Приклад очікуваних записів:

```bash
Started OpenBSD Secure Shell server.
Stopped OpenBSD Secure Shell server.
```

---

## Завдання 4. Створення власного сервісу

### 1. Створення bash-скрипта у домашньому каталозі

```bash
nano ~/myscript.sh
```

Вміст файлу:

```bash
#!/bin/bash

while true
do
    echo "$(date '+%Y-%m-%d %H:%M:%S') - Сервіс myscript працює" >> /tmp/myscript.log
    sleep 1
done
```

### 2. Надання прав на виконання скрипта

```bash
chmod +x ~/myscript.sh
```

### 3. Перевірка роботи скрипта вручну

```bash
~/myscript.sh
```

Після перевірки зупинити виконання комбінацією клавіш:

```bash
Ctrl + C
```

Перевірити, що дані записуються у файл:

```bash
tail -n 10 /tmp/myscript.log
```

### 4. Створення файлу конфігурації сервісу

```bash
sudo nano /etc/systemd/system/myscript.service
```

Вміст файлу:

```ini
[Unit]
Description=My custom script service
After=network.target

[Service]
Type=simple
ExecStart=/home/$USER/myscript.sh
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

> У файлі сервісу замість `$USER` потрібно вказати реальне імʼя користувача Linux.  
> Наприклад:

```ini
ExecStart=/home/vladyslav/myscript.sh
```

### 5. Перезавантаження конфігурації `systemd`

```bash
sudo systemctl daemon-reload
```

### 6. Запуск власного сервісу

```bash
sudo systemctl start myscript.service
```

### 7. Перевірка статусу сервісу

```bash
systemctl status myscript.service
```

Очікуваний результат:

```bash
Active: active (running)
```

### 8. Перевірка, що дані записуються у файл

```bash
tail -n 10 /tmp/myscript.log
```

Очікуваний результат:

```bash
2026-05-12 17:30:01 - Сервіс myscript працює
2026-05-12 17:30:02 - Сервіс myscript працює
2026-05-12 17:30:03 - Сервіс myscript працює
```

### 9. Додавання власного сервісу в автозавантаження

```bash
sudo systemctl enable myscript.service
```

### 10. Перевірка автозавантаження

```bash
systemctl is-enabled myscript.service
```

Очікуваний результат:

```bash
enabled
```

### 11. Додаткова перевірка журналу власного сервісу

```bash
sudo journalctl -u myscript.service -n 20
```

---

## Висновок

У ході виконання домашнього завдання було:

1. Оновлено список пакетів, встановлено, перевірено та видалено пакет `tree`.
2. Перевірено керування сервісом `ssh` через `systemctl`.
3. Переглянуто системні журнали через `/var/log` та `journalctl`.
4. Створено власний bash-скрипт і налаштовано його запуск через власний сервіс `myscript.service`.
5. Перевірено статус сервісу, запис даних у лог-файл та автозавантаження сервісу.
