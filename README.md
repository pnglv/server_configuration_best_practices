# Server configuration best practices

## Введение
На этой странице приведены лучшие практики по конфигурации серверов.
Этот репозиторий можно использовать как cheatsheet с обязательными шагами (проброс
ключей, отключение логина от рута и т.д.), так и более продвинутые темы (например port knocking).

Если у Вас есть предложения по улучшениям - добавляйте через MR.

## Introduction
This page provides best practices for server configuration.
This repository can be used as a cheatsheet for essential steps (key forwarding, disabling root login, etc.) as well as for more advanced topics (e.g., port knocking).

If you have suggestions for improvements, please submit them via a merge request (MR).

## Инструкция/Instruction

### Обновление системы, установка зависимостей (System update, dependency installation)
```bash
sudo apt-get update
sudo apt-get install -y vim tmux curl wget git
```

### Создание нового пользователя (Creating new user)
```bash
sudo adduser *username*
*new password*
*retype new password*
```

### Добавление нового пользователя в группу sudo (Adding new user to sudo group)
```bash
sudo adduser *username* sudo
```

### Пробросить ssh-ключ (forward ssh-key)
```bash
ssh-copy-id *username*@*server-ip*
```

### Настройка SSH (Setup SSH)
```bash
sudo vim /etc/ssh/sshd_config
    AllowUsers *username* root
    PermitRootLogin no
    PasswordAuthentication no
```

И перезапустим сервис (And restart the service)
```bash
sudo service ssh restart
```