# lesson_9
ДЗ. Инициализация системы. Systemd

# Домашнее задание
Systemd - создание unit-файла

# Исполнитель
Павел Смирнов

# Цель
Научиться редактировать существующие и создавать новые unit-файлы;
1. Написать service, который будет раз в 30 секунд мониторить лог на предмет наличия ключевого слова (файл лога и ключевое слово должны задаваться в /etc/default).
2. Установить spawn-fcgi и создать unit-файл (spawn-fcgi.sevice) с помощью переделки init-скрипта (https://gist.github.com/cea2k/1318020).
3. Доработать unit-файл Nginx (nginx.service) для запуска нескольких инстансов сервера с разными конфигурационными файлами одновременно.

# Среда выполнения
  VM VirtualBox 7.0.10, OS Ubuntu 24.04.03, srv1, 192.168.0.111, фс на LVM

# Команды и описание действий
## 1. Написать service, который будет раз в 30 секунд мониторить лог на предмет наличия ключевого слова

# Протокол выполнения
## 1. Написать service, который будет раз в 30 секунд мониторить лог на предмет наличия ключевого слова
``` root@srv2:~# cat > /etc/default/watchlog.env
# Configuration file for my watchlog service
# Place it to /etc/default

# File and word in that file that we will be monit
WORD="ALERT"
LOG=/var/log/watchlog.log
root@srv2:~# cat /etc/default/watchlog.env
# Configuration file for my watchlog service
# Place it to /etc/default

# File and word in that file that we will be monit
WORD="ALERT"
LOG=/var/log/watchlog.log
root@srv2:~# cp /var/log/auth.log /var/log/watchlog.log
root@srv2:~# vi /var/log/watchlog.log
root@srv2:~# cat /var/log/watchlog.log|grep -i ALERT
ALERT 2026-08-04T12:10:25.665186+00:00 srv2 sshd[2409]: pam_unix(sshd:session): session opened for user usr1(uid=1000) by usr1(uid=0)
2026-08-04T12:14:12.389683+00:00 srv2 alert!!! sudo: pam_unix(sudo-i:session): session opened for user root(uid=0) by usr1(uid=1000)
2026-08-04T12:35:02.044206+00:00 Alert srv2 CRON[3251]: pam_unix(cron:session): session opened for user root(uid=0) by root(uid=0)
root@srv2:~# cat > /opt/watchlog.sh
#!/bin/bash

WORD=$1
LOG=$2
DATE=`date`

if grep -i $WORD $LOG &> /dev/null
then
logger "$DATE: I found word, Master!"
else
exit 0
fi
root@srv2:~# cat /opt/watchlog.sh
#!/bin/bash

WORD=$1
LOG=$2
DATE=`date`

if grep -i $WORD $LOG &> /dev/null
then
logger "$DATE: I found word, Master!"
else
exit 0
fi
root@srv2:~#
root@srv2:~#
root@srv2:~# chmod +x /opt/watchlog.sh
root@srv2:~#
root@srv2:~# cat > /etc/systemd/system/watchlog.service
[Unit]
Description=My watchlog service

[Service]
Type=oneshot
EnvironmentFile=/etc/default/watchlog
ExecStart=/opt/watchlog.sh $WORD $LOG
root@srv2:~#
root@srv2:~# cat > /etc/systemd/system/watchlog.timer
[Unit]
Description=Run watchlog script every 30 second

[Timer]
# Run every 30 second
OnUnitActiveSec=30
Unit=watchlog.service

[Install]
WantedBy=multi-user.target
root@srv2:~#
root@srv2:~# systemctl start watchlog.timer
root@srv2:~# systemctl status watchlog.timer
● watchlog.timer - Run watchlog script every 30 second
     Loaded: loaded (/etc/systemd/system/watchlog.timer; disabled; preset: enab>
     Active: active (elapsed) since Tue 2026-08-04 20:33:05 UTC; 12s ago
    Trigger: n/a
   Triggers: ● watchlog.service

Aug 04 20:33:05 srv2 systemd[1]: Started watchlog.timer - Run watchlog script e>

root@srv2:~# systemctl stop watchlog.timer
root@srv2:~# vi /etc/sys
sysctl.conf  sysctl.d/    sysstat/     systemd/
root@srv2:~# vi /etc/systemd/system/watchlog.service
root@srv2:~# systemctl start watchlog.timer
root@srv2:~# tail -n 1000 /var/log/syslog  | grep word
2026-08-04T17:04:45.039947+00:00 srv2 kernel: systemd[1]: Started systemd-ask-password-wall.path - Forward Password Requests to Wall Directory Watch.
2026-08-04T17:04:45.040189+00:00 srv2 kernel: audit: type=1400 audit(1785863079.695:2): apparmor="STATUS" operation="profile_load" profile="unconfined" name="1password" pid=1736 comm="apparmor_parser"
2026-08-04T20:25:41.966205+00:00 srv2 root: : I found word, Master!
2026-08-04T20:41:46.653393+00:00 srv2 root: Tue Aug  4 08:41:46 PM UTC 2026: I found word, Master!
2026-08-04T21:06:27.376038+00:00 srv2 root: Tue Aug  4 09:06:27 PM UTC 2026: I found word, Master!
2026-08-04T21:20:33.931289+00:00 srv2 root: Tue Aug  4 09:20:33 PM UTC 2026: I found word, Master!
2026-08-04T21:21:43.935581+00:00 srv2 root: Tue Aug  4 09:21:43 PM UTC 2026: I found word, Master!
2026-08-04T21:22:53.930934+00:00 srv2 root: Tue Aug  4 09:22:53 PM UTC 2026: I found word, Master!
2026-08-04T21:24:03.992614+00:00 srv2 root: Tue Aug  4 09:24:03 PM UTC 2026: I found word, Master!
2026-08-04T21:25:03.936361+00:00 srv2 root: Tue Aug  4 09:25:03 PM UTC 2026: I found word, Master!
2026-08-04T21:26:03.933711+00:00 srv2 root: Tue Aug  4 09:26:03 PM UTC 2026: I found word, Master!
2026-08-04T21:27:03.941150+00:00 srv2 root: Tue Aug  4 09:27:03 PM UTC 2026: I found word, Master!
root@srv2:~# systemctl stop watchlog.timer
root@srv2:~#
``` 
> этот кусок был доработан на следующий день, даты отличаются
> причина странное поведение таймера при использовании OnUnitActiveSec=30 связка таймер+сервис не работала пока не перезапустил сервис вручную
> В некоторых источниках прочитал, что OnUnitActiveSec это отложенный запуск после старта юнита, а для циклов лучше использовать OnCalendar
``` 
root@srv2:~#
root@srv2:~#
root@srv2:~# systemctl stop watchlog.timer
root@srv2:~# vi /etc/systemd/system/watchlog.timer
root@srv2:~# systemctl daemon-reload
root@srv2:~# systemctl start watchlog.timer
root@srv2:~# systemctl status watchlog.timer
● watchlog.timer - Run watchlog script every 30 second
     Loaded: loaded (/etc/systemd/system/watchlog.timer; enabled; preset: enabled)
     Active: active (waiting) since Wed 2026-08-05 21:03:04 UTC; 21s ago
    Trigger: Wed 2026-08-05 21:03:30 UTC; 3s left
   Triggers: ● watchlog.service

Aug 05 21:03:04 srv2 systemd[1]: Started watchlog.timer - Run watchlog script every 30 second.
root@srv2:~# journalctl --since "2026-08-05 21:03:04"|grep word
Aug 05 21:03:04 srv2 root[6117]: Wed Aug  5 09:03:04 PM UTC 2026: I found word, Master!
Aug 05 21:03:34 srv2 root[6124]: Wed Aug  5 09:03:34 PM UTC 2026: I found word, Master!
Aug 05 21:04:06 srv2 root[6134]: Wed Aug  5 09:04:06 PM UTC 2026: I found word, Master!
Aug 05 21:04:34 srv2 root[6152]: Wed Aug  5 09:04:34 PM UTC 2026: I found word, Master!
Aug 05 21:05:07 srv2 root[6174]: Wed Aug  5 09:05:07 PM UTC 2026: I found word, Master!
Aug 05 21:05:31 srv2 root[6188]: Wed Aug  5 09:05:31 PM UTC 2026: I found word, Master!
Aug 05 21:06:24 srv2 root[6195]: Wed Aug  5 09:06:24 PM UTC 2026: I found word, Master!
root@srv2:~# systemctl stop watchlog.timer
root@srv2:~# сфе /etc/systemd/system/watchlog.timer
сфе: command not found
root@srv2:~# cat /etc/systemd/system/watchlog.timer
[Unit]
Description=Run watchlog script every 30 second

[Timer]
# Run every 30 second
#OnUnitActiveSec=30
OnCalendar=*:*:0,30
Persistent=true
Unit=watchlog.service

[Install]
WantedBy=multi-user.target
root@srv2:~#

``` 




