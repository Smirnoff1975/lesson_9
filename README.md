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
```
root@srv2:~# cat > /etc/default/watchlog.env
# Configuration file for my watchlog service
# Place it to /etc/default

# File and word in that file that we will be monit
WORD="ALERT"
LOG=/var/log/watchlog.log
```
> создаем файл с необходимыми нам переменными для нового сервиса
```
root@srv2:~# cat /etc/default/watchlog.env
> смотрим что все сохранилось
root@srv2:~# cp /var/log/auth.log /var/log/watchlog.log
root@srv2:~# vi /var/log/watchlog.log
root@srv2:~# cat /var/log/watchlog.log|grep -i ALERT
ALERT 2026-08-04T12:10:25.665186+00:00 srv2 sshd[2409]: pam_unix(sshd:session): session opened for user usr1(uid=1000) by usr1(uid=0)
2026-08-04T12:14:12.389683+00:00 srv2 alert!!! sudo: pam_unix(sudo-i:session): session opened for user root(uid=0) by usr1(uid=1000)
2026-08-04T12:35:02.044206+00:00 Alert srv2 CRON[3251]: pam_unix(cron:session): session opened for user root(uid=0) by root(uid=0)
```
> готовим тестовый лог файл с внедренными словами ALERT
```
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
```
> создаем bash скрипт, которому в качестве параметров передаются искомая строка и проверяемый лог файл, который будет сканироваться при
> помощи grep, в случае нахождения фразы будет выполнена запись в syslog об этом.
```
root@srv2:~#
root@srv2:~# chmod +x /opt/watchlog.sh
```
> устанавливаем атрибут выполнения для всех
```
root@srv2:~#
root@srv2:~# cat > /etc/systemd/system/watchlog.service
[Unit]
Description=My watchlog service

[Service]
Type=oneshot
EnvironmentFile=/etc/default/watchlog
ExecStart=/opt/watchlog.sh $WORD $LOG
root@srv2:~#
```
> создаем файл с описанием нового сервиса
```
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
```
> создаем юнит - таймер, который будет запускать наш сервис каждые 30 сек
```
root@srv2:~# systemctl start watchlog.timer
```
> запуск таймера и проверка его статуса
```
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
```
> спустя некоторое время проверил новые записи в syslog и остановил watchlog.timer
```
root@srv2:~#
``` 
> этот кусок был доработан на следующий день, даты отличаются
> причина странное поведение таймера при использовании OnUnitActiveSec=30 связка таймер+сервис не работала пока не перезапустил сервис вручную
> В некоторых источниках прочитал, что OnUnitActiveSec это отложенный запуск после старта юнита, а для циклов лучше использовать OnCalendar
> все заработало, хотя по времени срабатывания все так же криво.
``` 
root@srv2:~# systemctl stop watchlog.timer
root@srv2:~# vi /etc/systemd/system/watchlog.timer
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
root@srv2:~# systemctl daemon-reload
root@srv2:~# systemctl start watchlog.timer
```
> вносим правку с OnCalendar, на всякий случай перечитываем конфигурации сервисов и запускаем наш таймер
```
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
```
>  видим новые записи, останавливаем таймер

## 2. Установить spawn-fcgi и создать unit-файл (spawn-fcgi.sevice) с помощью переделки init-скрипта (https://gist.github.com/cea2k/1318020).

> устанавливаем spawn-fcgi и необходимые ему пакеты
```
root@srv2:~# apt install spawn-fcgi php php-cgi php-cli \
 apache2 libapache2-mod-fcgid -y
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
```
> ... сократил длинный вывод установки пакетов
```
Scanning processes...
Scanning linux images...

Running kernel seems to be up-to-date.

No services need to be restarted.

No containers need to be restarted.

No user sessions are running outdated binaries.

No VM guests are running outdated hypervisor (qemu) binaries on this host.
root@srv2:~# systemctl stop nginx.service
root@srv2:~# systemctl start apache2.service
```
> для опыта не важно, но apache не хотел стартовать из-за nginx, остановил его и apache завелся
> далее создаем папке для файла fcgi.conf, настройки сервиса и заполняем его
```
root@srv2:~# mkdir /etc/spawn-fcgi
root@srv2:~# cat > /etc/spawn-fcgi/fcgi.conf
# You must set some working options before the "spawn-fcgi" service will work.
# If SOCKET points to a file, then this file is cleaned up by the init script.
#
# See spawn-fcgi(1) for all possible options.
#
# Example :
SOCKET=/var/run/php-fcgi.sock
OPTIONS="-u www-data -g www-data -s $SOCKET -S -M 0600 -C 32 -F 1 -- /usr/bin/php-cgi"
```
> создаем описание нового сервиса spawn-fcgi.service
```
root@srv2:~# cat > /etc/systemd/system/spawn-fcgi.service
[Unit]
Description=Spawn-fcgi startup service by Otus
After=network.target

[Service]
Type=simple
PIDFile=/var/run/spawn-fcgi.pid
EnvironmentFile=/etc/spawn-fcgi/fcgi.conf
ExecStart=/usr/bin/spawn-fcgi -n $OPTIONS
KillMode=process

[Install]
WantedBy=multi-user.target
root@srv2:~#
root@srv2:~#
```
> запускаем сервис и смотрим его статус
```
root@srv2:~# systemctl start spawn-fcgi
root@srv2:~# systemctl status spawn-fcgi
● spawn-fcgi.service - Spawn-fcgi startup service by Otus
     Loaded: loaded (/etc/systemd/system/spawn-fcgi.service; disabled; preset: >
     Active: active (running) since Tue 2026-08-04 22:18:19 UTC; 13s ago
   Main PID: 14492 (php-cgi)
      Tasks: 33 (limit: 4601)
     Memory: 14.3M (peak: 14.4M)
        CPU: 51ms
     CGroup: /system.slice/spawn-fcgi.service
             ├─14492 /usr/bin/php-cgi
             ├─14493 /usr/bin/php-cgi
             ├─14494 /usr/bin/php-cgi
             ├─14495 /usr/bin/php-cgi
             ├─14496 /usr/bin/php-cgi
             ├─14497 /usr/bin/php-cgi
             ├─14498 /usr/bin/php-cgi
             ├─14499 /usr/bin/php-cgi
             ├─14500 /usr/bin/php-cgi
             ├─14501 /usr/bin/php-cgi
             ├─14502 /usr/bin/php-cgi
             ├─14503 /usr/bin/php-cgi
             ├─14504 /usr/bin/php-cgi
             ├─14505 /usr/bin/php-cgi
             ├─14506 /usr/bin/php-cgi
             ├─14507 /usr/bin/php-cgi
             ├─14508 /usr/bin/php-cgi
             ├─14509 /usr/bin/php-cgi
             ├─14510 /usr/bin/php-cgi
root@srv2:~#
root@srv2:~#
root@srv2:~# systemctl stop spawn-fcgi
root@srv2:~# systemctl stop apache2.service
```
> Работает! Останавливаем сервис.

## 3. Доработать unit-файл Nginx (nginx.service) для запуска нескольких инстансов сервера с разными конфигурационными файлами одновременно.
```
root@srv2:/#
root@srv2:/# cd /etc/nginx/
```
> переходим в папку с настройками nginx
```
root@srv2:/etc/nginx# ls
conf.d          koi-win            nginx-first.conf   sites-enabled
default.rez     mime.types         nginx-second.conf  snippets
etc             modules-available  nginx.tar          uwsgi_params
fastcgi.conf    modules-enabled    proxy_params       win-utf
fastcgi_params  nginx.conf         scgi_params
koi-utf         nginx.conf.org     sites-available
root@srv2:/etc/nginx# cd sites-enabled/
root@srv2:/etc/nginx/sites-enabled# ls -l
total 0
lrwxrwxrwx 1 root root 34 Aug  9 15:32 default -> /etc/nginx/sites-available/default
root@srv2:/etc/nginx/sites-enabled# rm default
```
> сразу отключаем (удаляем симлинк) настройки сервера по умолчанию /etc/nginx/sites-available/default иначе не запустится второй инстанс.
```
root@srv2:/etc/nginx/sites-enabled# cd ..
root@srv2:/etc/nginx# cp nginx.conf nginx-first.conf
root@srv2:/etc/nginx# cp nginx.conf nginx-second.conf
```
> c nginx.conf делаем копии конфиг-файлов для обоих инстансов
```
root@srv2:/etc/nginx# nano nginx-first.conf
root@srv2:/etc/nginx# nano nginx-second.conf
```
> вносим правки: корректно оформляем секцию server, прописываем порты слушателя, корень и индекс (корень будет один, индекс файлы разные для наглядности)
> первая конфигурация
<img width="806" height="639" alt="image" src="https://github.com/user-attachments/assets/46c5d7aa-4659-4a53-b521-35b02fd637d0" />
> вторая конфигурация
<img width="799" height="638" alt="image" src="https://github.com/user-attachments/assets/9b1ce040-6446-47f3-8ebe-1c1da8f3965b" />

```
root@srv2:/etc/nginx# vi /etc/systemd/system/nginx@.service
```
> создаем описание нового сервиса-шаблона, за основу берем оригинальный /usr/lib/systemd/system/nginx.service
<img width="804" height="637" alt="image" src="https://github.com/user-attachments/assets/df4faea1-9354-430e-9e76-08295417dd1d" />

```
root@srv2:/etc/nginx# cd /var/www/html/
root@srv2:/var/www/html# cp index.nginx-debian.html index9001.html
root@srv2:/var/www/html# cp index.nginx-debian.html index9002.html
root@srv2:/var/www/html# nano index9001.html
root@srv2:/var/www/html# nano index9002.html
```
> index9001.html, index9002.html это копии заглушки nginx в заголовке которых добавил (PORT 9001) и (PORT 9002) соответственно

```
root@srv2:/var/www/html#
root@srv2:/var/www/html#
root@srv2:/var/www/html#
root@srv2:/var/www/html#
root@srv2:/var/www/html# systemctl start nginx@first.service
root@srv2:/var/www/html# systemctl start nginx@second.service
root@srv2:/var/www/html# systemctl status nginx@second.service
```
> запускаем первый сервис, затем второй и смотрим статус последнего
```
● nginx@second.service - A high performance web server and a reverse proxy server
     Loaded: loaded (/etc/systemd/system/nginx@.service; disabled; preset: enabled)
     Active: active (running) since Sun 2026-08-09 16:24:47 UTC; 3min 3s ago
       Docs: man:nginx(8)
    Process: 5910 ExecStartPre=/usr/sbin/nginx -t -c /etc/nginx/nginx-second.conf -q -g daemon on; mast>
    Process: 5911 ExecStart=/usr/sbin/nginx -c /etc/nginx/nginx-second.conf -g daemon on; master_proces>
   Main PID: 5913 (nginx)
      Tasks: 3 (limit: 4601)
     Memory: 2.4M (peak: 2.8M)
        CPU: 23ms
     CGroup: /system.slice/system-nginx.slice/nginx@second.service
             ├─5913 "nginx: master process /usr/sbin/nginx -c /etc/nginx/nginx-second.conf -g daemon on>
             ├─5914 "nginx: worker process"
             └─5915 "nginx: worker process"

Aug 09 16:24:47 srv2 systemd[1]: Starting nginx@second.service - A high performance web server and a re>
Aug 09 16:24:47 srv2 systemd[1]: Started nginx@second.service - A high performance web server and a rev>

```
> Сервис работает! Посмотрим расклад по портам, слушаются 9001, 9002 как и задумано
```
root@srv2:/var/www/html# ss -tnulp | grep nginx
tcp   LISTEN 0      511          0.0.0.0:9002       0.0.0.0:*    users:(("nginx",pid=5915,fd=5),("nginx",pid=5914,fd=5),("nginx",pid=5913,fd=5))
tcp   LISTEN 0      511          0.0.0.0:9001       0.0.0.0:*    users:(("nginx",pid=5906,fd=5),("nginx",pid=5905,fd=5),("nginx",pid=5904,fd=5))
tcp   LISTEN 0      511             [::]:9002          [::]:*    users:(("nginx",pid=5915,fd=6),("nginx",pid=5914,fd=6),("nginx",pid=5913,fd=6))
tcp   LISTEN 0      511             [::]:9001          [::]:*    users:(("nginx",pid=5906,fd=6),("nginx",pid=5905,fd=6),("nginx",pid=5904,fd=6))
root@srv2:/var/www/html# ps afx | grep nginx
   5946 pts/2    S+     0:00  |                       \_ grep --color=auto nginx
   5904 ?        Ss     0:00 nginx: master process /usr/sbin/nginx -c /etc/nginx/nginx-first.conf -g daemon on; master_process on;
   5905 ?        S      0:00  \_ nginx: worker process
   5906 ?        S      0:00  \_ nginx: worker process
   5913 ?        Ss     0:00 nginx: master process /usr/sbin/nginx -c /etc/nginx/nginx-second.conf -g daemon on; master_process on;
   5914 ?        S      0:00  \_ nginx: worker process
   5915 ?        S      0:00  \_ nginx: worker process
```
> по процессам тоже красиво
> с удаленного пк открываем по очереди 192.168.0.110:9001 и  192.168.0.110:9002 - открываются! с соответствующими надписями

<img width="1400" height="374" alt="image" src="https://github.com/user-attachments/assets/8519f7c9-4a9b-4fdf-940f-57c2ed7d1f16" />
<img width="1389" height="431" alt="image" src="https://github.com/user-attachments/assets/df4ac507-d5fa-4662-ad71-31992b4e3b22" />





# Протокол выполнения
## 1. Написать service, который будет раз в 30 секунд мониторить лог на предмет наличия ключевого слова
```
root@srv2:~#
root@srv2:~# cat > /etc/default/watchlog.env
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
> все заработало, хотя по времени срабатывания все так же криво.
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
## 2. Установить spawn-fcgi и создать unit-файл (spawn-fcgi.sevice) с помощью переделки init-скрипта (https://gist.github.com/cea2k/1318020).
```
root@srv2:~# apt install spawn-fcgi php php-cgi php-cli \
 apache2 libapache2-mod-fcgid -y
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
The following additional packages will be installed:
  apache2-bin apache2-data apache2-utils libapache2-mod-php8.3 libapr1t64
  libaprutil1-dbd-sqlite3 libaprutil1-ldap libaprutil1t64 liblua5.4-0
  php-common php8.3 php8.3-cgi php8.3-cli php8.3-common php8.3-opcache
  php8.3-readline ssl-cert
Suggested packages:
  apache2-doc apache2-suexec-pristine | apache2-suexec-custom php-pear
The following NEW packages will be installed:
  apache2 apache2-bin apache2-data apache2-utils libapache2-mod-fcgid
  libapache2-mod-php8.3 libapr1t64 libaprutil1-dbd-sqlite3 libaprutil1-ldap
  libaprutil1t64 liblua5.4-0 php php-cgi php-cli php-common php8.3 php8.3-cgi
  php8.3-cli php8.3-common php8.3-opcache php8.3-readline spawn-fcgi ssl-cert
0 upgraded, 23 newly installed, 0 to remove and 74 not upgraded.
Need to get 8,972 kB of archives.
After this operation, 42.2 MB of additional disk space will be used.
Get:1 http://ru.archive.ubuntu.com/ubuntu noble-updates/main amd64 libapr1t64 amd64 1.7.2-3.1ubuntu0.1 [108 kB]
Get:2 http://ru.archive.ubuntu.com/ubuntu noble/main amd64 libaprutil1t64 amd64 1.6.3-1.1ubuntu7 [91.9 kB]
Get:3 http://ru.archive.ubuntu.com/ubuntu noble/main amd64 libaprutil1-dbd-sqlite3 amd64 1.6.3-1.1ubuntu7 [11.2 kB]
Get:4 http://ru.archive.ubuntu.com/ubuntu noble/main amd64 libaprutil1-ldap amd64 1.6.3-1.1ubuntu7 [9,116 B]
Get:5 http://ru.archive.ubuntu.com/ubuntu noble/main amd64 liblua5.4-0 amd64 5.4.6-3build2 [166 kB]
Get:6 http://ru.archive.ubuntu.com/ubuntu noble-updates/main amd64 apache2-bin amd64 2.4.58-1ubuntu8.15 [1,338 kB]
Get:7 http://ru.archive.ubuntu.com/ubuntu noble-updates/main amd64 apache2-data all 2.4.58-1ubuntu8.15 [163 kB]
Get:8 http://ru.archive.ubuntu.com/ubuntu noble-updates/main amd64 apache2-utils amd64 2.4.58-1ubuntu8.15 [99.7 kB]
Get:9 http://ru.archive.ubuntu.com/ubuntu noble-updates/main amd64 apache2 amd64 2.4.58-1ubuntu8.15 [90.2 kB]
Get:10 http://ru.archive.ubuntu.com/ubuntu noble/universe amd64 libapache2-mod-fcgid amd64 1:2.3.9-4 [64.9 kB]
Get:11 http://ru.archive.ubuntu.com/ubuntu noble/main amd64 php-common all 2:93ubuntu2 [13.9 kB]
Get:12 http://ru.archive.ubuntu.com/ubuntu noble-updates/main amd64 php8.3-common amd64 8.3.6-0ubuntu0.24.04.10 [742 kB]
Get:13 http://ru.archive.ubuntu.com/ubuntu noble-updates/main amd64 php8.3-opcache amd64 8.3.6-0ubuntu0.24.04.10 [372 kB]
Get:14 http://ru.archive.ubuntu.com/ubuntu noble-updates/main amd64 php8.3-readline amd64 8.3.6-0ubuntu0.24.04.10 [13.5 kB]
Get:15 http://ru.archive.ubuntu.com/ubuntu noble-updates/main amd64 php8.3-cli amd64 8.3.6-0ubuntu0.24.04.10 [1,916 kB]
Get:16 http://ru.archive.ubuntu.com/ubuntu noble-updates/main amd64 libapache2-mod-php8.3 amd64 8.3.6-0ubuntu0.24.04.10 [1,848 kB]
Get:17 http://ru.archive.ubuntu.com/ubuntu noble-updates/main amd64 php8.3-cgi amd64 8.3.6-0ubuntu0.24.04.10 [1,871 kB]
Get:18 http://ru.archive.ubuntu.com/ubuntu noble-updates/main amd64 php8.3 all 8.3.6-0ubuntu0.24.04.10 [9,172 B]
Get:19 http://ru.archive.ubuntu.com/ubuntu noble/main amd64 php all 2:8.3+93ubuntu2 [4,076 B]
Get:20 http://ru.archive.ubuntu.com/ubuntu noble/main amd64 php-cgi all 2:8.3+93ubuntu2 [4,636 B]
Get:21 http://ru.archive.ubuntu.com/ubuntu noble/main amd64 php-cli all 2:8.3+93ubuntu2 [4,584 B]
Get:22 http://ru.archive.ubuntu.com/ubuntu noble/main amd64 ssl-cert all 1.1.2ubuntu1 [17.8 kB]
Get:23 http://ru.archive.ubuntu.com/ubuntu noble/universe amd64 spawn-fcgi amd64 1.6.4-2 [14.9 kB]
Fetched 8,972 kB in 1s (6,449 kB/s)
Preconfiguring packages ...
Selecting previously unselected package libapr1t64:amd64.
(Reading database ... 127006 files and directories currently installed.)
Preparing to unpack .../00-libapr1t64_1.7.2-3.1ubuntu0.1_amd64.deb ...
Unpacking libapr1t64:amd64 (1.7.2-3.1ubuntu0.1) ...
Selecting previously unselected package libaprutil1t64:amd64.
Preparing to unpack .../01-libaprutil1t64_1.6.3-1.1ubuntu7_amd64.deb ...
Unpacking libaprutil1t64:amd64 (1.6.3-1.1ubuntu7) ...
Selecting previously unselected package libaprutil1-dbd-sqlite3:amd64.
Preparing to unpack .../02-libaprutil1-dbd-sqlite3_1.6.3-1.1ubuntu7_amd64.deb ...
Unpacking libaprutil1-dbd-sqlite3:amd64 (1.6.3-1.1ubuntu7) ...
Selecting previously unselected package libaprutil1-ldap:amd64.
Preparing to unpack .../03-libaprutil1-ldap_1.6.3-1.1ubuntu7_amd64.deb ...
Unpacking libaprutil1-ldap:amd64 (1.6.3-1.1ubuntu7) ...
Selecting previously unselected package liblua5.4-0:amd64.
Preparing to unpack .../04-liblua5.4-0_5.4.6-3build2_amd64.deb ...
Unpacking liblua5.4-0:amd64 (5.4.6-3build2) ...
Selecting previously unselected package apache2-bin.
Preparing to unpack .../05-apache2-bin_2.4.58-1ubuntu8.15_amd64.deb ...
Unpacking apache2-bin (2.4.58-1ubuntu8.15) ...
Selecting previously unselected package apache2-data.
Preparing to unpack .../06-apache2-data_2.4.58-1ubuntu8.15_all.deb ...
Unpacking apache2-data (2.4.58-1ubuntu8.15) ...
Selecting previously unselected package apache2-utils.
Preparing to unpack .../07-apache2-utils_2.4.58-1ubuntu8.15_amd64.deb ...
Unpacking apache2-utils (2.4.58-1ubuntu8.15) ...
Selecting previously unselected package apache2.
Preparing to unpack .../08-apache2_2.4.58-1ubuntu8.15_amd64.deb ...
Unpacking apache2 (2.4.58-1ubuntu8.15) ...
Selecting previously unselected package libapache2-mod-fcgid.
Preparing to unpack .../09-libapache2-mod-fcgid_1%3a2.3.9-4_amd64.deb ...
Unpacking libapache2-mod-fcgid (1:2.3.9-4) ...
Selecting previously unselected package php-common.
Preparing to unpack .../10-php-common_2%3a93ubuntu2_all.deb ...
Unpacking php-common (2:93ubuntu2) ...
Selecting previously unselected package php8.3-common.
Preparing to unpack .../11-php8.3-common_8.3.6-0ubuntu0.24.04.10_amd64.deb ...
Unpacking php8.3-common (8.3.6-0ubuntu0.24.04.10) ...
Selecting previously unselected package php8.3-opcache.
Preparing to unpack .../12-php8.3-opcache_8.3.6-0ubuntu0.24.04.10_amd64.deb ...
Unpacking php8.3-opcache (8.3.6-0ubuntu0.24.04.10) ...
Selecting previously unselected package php8.3-readline.
Preparing to unpack .../13-php8.3-readline_8.3.6-0ubuntu0.24.04.10_amd64.deb ...
Unpacking php8.3-readline (8.3.6-0ubuntu0.24.04.10) ...
Selecting previously unselected package php8.3-cli.
Preparing to unpack .../14-php8.3-cli_8.3.6-0ubuntu0.24.04.10_amd64.deb ...
Unpacking php8.3-cli (8.3.6-0ubuntu0.24.04.10) ...
Selecting previously unselected package libapache2-mod-php8.3.
Preparing to unpack .../15-libapache2-mod-php8.3_8.3.6-0ubuntu0.24.04.10_amd64.deb ...
Unpacking libapache2-mod-php8.3 (8.3.6-0ubuntu0.24.04.10) ...
Selecting previously unselected package php8.3-cgi.
Preparing to unpack .../16-php8.3-cgi_8.3.6-0ubuntu0.24.04.10_amd64.deb ...
Unpacking php8.3-cgi (8.3.6-0ubuntu0.24.04.10) ...
Selecting previously unselected package php8.3.
Preparing to unpack .../17-php8.3_8.3.6-0ubuntu0.24.04.10_all.deb ...
Unpacking php8.3 (8.3.6-0ubuntu0.24.04.10) ...
Selecting previously unselected package php.
Preparing to unpack .../18-php_2%3a8.3+93ubuntu2_all.deb ...
Unpacking php (2:8.3+93ubuntu2) ...
Selecting previously unselected package php-cgi.
Preparing to unpack .../19-php-cgi_2%3a8.3+93ubuntu2_all.deb ...
Unpacking php-cgi (2:8.3+93ubuntu2) ...
Selecting previously unselected package php-cli.
Preparing to unpack .../20-php-cli_2%3a8.3+93ubuntu2_all.deb ...
Unpacking php-cli (2:8.3+93ubuntu2) ...
Selecting previously unselected package ssl-cert.
Preparing to unpack .../21-ssl-cert_1.1.2ubuntu1_all.deb ...
Unpacking ssl-cert (1.1.2ubuntu1) ...
Selecting previously unselected package spawn-fcgi.
Preparing to unpack .../22-spawn-fcgi_1.6.4-2_amd64.deb ...
Unpacking spawn-fcgi (1.6.4-2) ...
Setting up php-common (2:93ubuntu2) ...
Created symlink /etc/systemd/system/timers.target.wants/phpsessionclean.timer → /usr/lib/systemd/system/phpsessionclean.timer.
Setting up php8.3-common (8.3.6-0ubuntu0.24.04.10) ...

Creating config file /etc/php/8.3/mods-available/calendar.ini with new version

Creating config file /etc/php/8.3/mods-available/ctype.ini with new version

Creating config file /etc/php/8.3/mods-available/exif.ini with new version

Creating config file /etc/php/8.3/mods-available/fileinfo.ini with new version

Creating config file /etc/php/8.3/mods-available/ffi.ini with new version

Creating config file /etc/php/8.3/mods-available/ftp.ini with new version

Creating config file /etc/php/8.3/mods-available/gettext.ini with new version

Creating config file /etc/php/8.3/mods-available/iconv.ini with new version

Creating config file /etc/php/8.3/mods-available/pdo.ini with new version

Creating config file /etc/php/8.3/mods-available/phar.ini with new version

Creating config file /etc/php/8.3/mods-available/posix.ini with new version

Creating config file /etc/php/8.3/mods-available/shmop.ini with new version

Creating config file /etc/php/8.3/mods-available/sockets.ini with new version

Creating config file /etc/php/8.3/mods-available/sysvmsg.ini with new version

Creating config file /etc/php/8.3/mods-available/sysvsem.ini with new version

Creating config file /etc/php/8.3/mods-available/sysvshm.ini with new version

Creating config file /etc/php/8.3/mods-available/tokenizer.ini with new version
Setting up php8.3-readline (8.3.6-0ubuntu0.24.04.10) ...

Creating config file /etc/php/8.3/mods-available/readline.ini with new version
Setting up ssl-cert (1.1.2ubuntu1) ...
Created symlink /etc/systemd/system/multi-user.target.wants/ssl-cert.service → /usr/lib/systemd/system/ssl-cert.service.
Setting up libapr1t64:amd64 (1.7.2-3.1ubuntu0.1) ...
Setting up liblua5.4-0:amd64 (5.4.6-3build2) ...
Setting up apache2-data (2.4.58-1ubuntu8.15) ...
Setting up spawn-fcgi (1.6.4-2) ...
Setting up php8.3-opcache (8.3.6-0ubuntu0.24.04.10) ...

Creating config file /etc/php/8.3/mods-available/opcache.ini with new version
Setting up libaprutil1t64:amd64 (1.6.3-1.1ubuntu7) ...
Setting up libaprutil1-ldap:amd64 (1.6.3-1.1ubuntu7) ...
Setting up php8.3-cli (8.3.6-0ubuntu0.24.04.10) ...
update-alternatives: using /usr/bin/php8.3 to provide /usr/bin/php (php) in auto mode
update-alternatives: using /usr/bin/phar8.3 to provide /usr/bin/phar (phar) in auto mode
update-alternatives: using /usr/bin/phar.phar8.3 to provide /usr/bin/phar.phar (phar.phar) in auto mode

Creating config file /etc/php/8.3/cli/php.ini with new version
Setting up libaprutil1-dbd-sqlite3:amd64 (1.6.3-1.1ubuntu7) ...
Setting up php8.3-cgi (8.3.6-0ubuntu0.24.04.10) ...
update-alternatives: using /usr/bin/php-cgi8.3 to provide /usr/bin/php-cgi (php-cgi) in auto mode
update-alternatives: using /usr/lib/cgi-bin/php8.3 to provide /usr/lib/cgi-bin/php (php-cgi-bin) in auto mode

Creating config file /etc/php/8.3/cgi/php.ini with new version
Setting up php8.3 (8.3.6-0ubuntu0.24.04.10) ...
Setting up php-cli (2:8.3+93ubuntu2) ...
update-alternatives: using /usr/bin/php.default to provide /usr/bin/php (php) in auto mode
update-alternatives: using /usr/bin/phar.default to provide /usr/bin/phar (phar) in auto mode
update-alternatives: using /usr/bin/phar.phar.default to provide /usr/bin/phar.phar (phar.phar) in auto mode
Setting up php-cgi (2:8.3+93ubuntu2) ...
update-alternatives: using /usr/bin/php-cgi.default to provide /usr/bin/php-cgi (php-cgi) in auto mode
update-alternatives: using /usr/lib/cgi-bin/php.default to provide /usr/lib/cgi-bin/php (php-cgi-bin) in auto mode
Setting up apache2-utils (2.4.58-1ubuntu8.15) ...
Setting up php (2:8.3+93ubuntu2) ...
Setting up apache2-bin (2.4.58-1ubuntu8.15) ...
Setting up libapache2-mod-php8.3 (8.3.6-0ubuntu0.24.04.10) ...
Package apache2 is not configured yet. Will defer actions by package libapache2-mod-php8.3.

Creating config file /etc/php/8.3/apache2/php.ini with new version
No module matches
Setting up libapache2-mod-fcgid (1:2.3.9-4) ...
Package apache2 is not configured yet. Will defer actions by package libapache2-mod-fcgid.
Setting up apache2 (2.4.58-1ubuntu8.15) ...
Enabling module mpm_event.
Enabling module authz_core.
Enabling module authz_host.
Enabling module authn_core.
Enabling module auth_basic.
Enabling module access_compat.
Enabling module authn_file.
Enabling module authz_user.
Enabling module alias.
Enabling module dir.
Enabling module autoindex.
Enabling module env.
Enabling module mime.
Enabling module negotiation.
Enabling module setenvif.
Enabling module filter.
Enabling module deflate.
Enabling module status.
Enabling module reqtimeout.
Enabling conf charset.
Enabling conf localized-error-pages.
Enabling conf other-vhosts-access-log.
Enabling conf security.
Enabling conf serve-cgi-bin.
Enabling site 000-default.
info: Switch to mpm prefork for package libapache2-mod-php8.3
Module mpm_event disabled.
Enabling module mpm_prefork.
info: Executing deferred 'a2enmod php8.3' for package libapache2-mod-php8.3
Enabling module php8.3.
info: Executing deferred 'a2enmod fcgid' for package libapache2-mod-fcgid
Enabling module fcgid.
Created symlink /etc/systemd/system/multi-user.target.wants/apache2.service → /usr/lib/systemd/system/apache2.service.
Could not execute systemctl:  at /usr/bin/deb-systemd-invoke line 148.
Created symlink /etc/systemd/system/multi-user.target.wants/apache-htcacheclean.service → /usr/lib/systemd/system/apache-htcacheclean.service.
Processing triggers for ufw (0.36.2-6) ...
Processing triggers for man-db (2.12.0-4build2) ...
Processing triggers for libc-bin (2.39-0ubuntu8.7) ...
Processing triggers for php8.3-cli (8.3.6-0ubuntu0.24.04.10) ...
Processing triggers for php8.3-cgi (8.3.6-0ubuntu0.24.04.10) ...
Processing triggers for libapache2-mod-php8.3 (8.3.6-0ubuntu0.24.04.10) ...
Job for apache2.service failed because the control process exited with error code.
See "systemctl status apache2.service" and "journalctl -xeu apache2.service" for details.
invoke-rc.d: initscript apache2, action "restart" failed.
× apache2.service - The Apache HTTP Server
     Loaded: loaded (/usr/lib/systemd/system/apache2.service; enabled; preset: enabled)
     Active: failed (Result: exit-code) since Tue 2026-08-04 21:53:29 UTC; 17ms ago
       Docs: https://httpd.apache.org/docs/2.4/
    Process: 14073 ExecStart=/usr/sbin/apachectl start (code=exited, status=1/FAILURE)
        CPU: 27ms

Aug 04 21:53:29 srv2 systemd[1]: Starting apache2.service - The Apache HTTP Server...
Aug 04 21:53:29 srv2 apachectl[14075]: AH00558: apache2: Could not reliably determine the server's fully qualified domain name, using 127.0.1.1. Set the 'ServerName' directive globally to suppress this message
Aug 04 21:53:29 srv2 apachectl[14075]: (98)Address already in use: AH00072: make_sock: could not bind to address [::]:80
Aug 04 21:53:29 srv2 apachectl[14075]: (98)Address already in use: AH00072: make_sock: could not bind to address 0.0.0.0:80
Aug 04 21:53:29 srv2 apachectl[14075]: no listening sockets available, shutting down
Aug 04 21:53:29 srv2 apachectl[14075]: AH00015: Unable to open logs
Aug 04 21:53:29 srv2 systemd[1]: apache2.service: Control process exited, code=exited, status=1/FAILURE
Aug 04 21:53:29 srv2 systemd[1]: apache2.service: Failed with result 'exit-code'.
Aug 04 21:53:29 srv2 systemd[1]: Failed to start apache2.service - The Apache HTTP Server.
Scanning processes...
Scanning linux images...

Running kernel seems to be up-to-date.

No services need to be restarted.

No containers need to be restarted.

No user sessions are running outdated binaries.

No VM guests are running outdated hypervisor (qemu) binaries on this host.
root@srv2:~# systemctl stop nginx.service
root@srv2:~# systemctl start apache2.service
root@srv2:~# systemctl stop nginx.service
root@srv2:~#
root@srv2:~# mkdir /etc/spawn-fcgi
root@srv2:~# cat > /etc/spawn-fcgi/fcgi.conf
# You must set some working options before the "spawn-fcgi" service will work.
# If SOCKET points to a file, then this file is cleaned up by the init script.
#
# See spawn-fcgi(1) for all possible options.
#
# Example :
SOCKET=/var/run/php-fcgi.sock
OPTIONS="-u www-data -g www-data -s $SOCKET -S -M 0600 -C 32 -F 1 -- /usr/bin/ph                                   p-cgi"
root@srv2:~# cat > /etc/systemd/system/spawn-fcgi.service
[Unit]
Description=Spawn-fcgi startup service by Otus
After=network.target

[Service]
Type=simple
PIDFile=/var/run/spawn-fcgi.pid
EnvironmentFile=/etc/spawn-fcgi/fcgi.conf
ExecStart=/usr/bin/spawn-fcgi -n $OPTIONS
KillMode=process

[Install]
WantedBy=multi-user.target
root@srv2:~#
root@srv2:~#
root@srv2:~# systemctl start spawn-fcgi
root@srv2:~# systemctl status spawn-fcgi
● spawn-fcgi.service - Spawn-fcgi startup service by Otus
     Loaded: loaded (/etc/systemd/system/spawn-fcgi.service; disabled; preset: >
     Active: active (running) since Tue 2026-08-04 22:18:19 UTC; 13s ago
   Main PID: 14492 (php-cgi)
      Tasks: 33 (limit: 4601)
     Memory: 14.3M (peak: 14.4M)
        CPU: 51ms
     CGroup: /system.slice/spawn-fcgi.service
             ├─14492 /usr/bin/php-cgi
             ├─14493 /usr/bin/php-cgi
             ├─14494 /usr/bin/php-cgi
             ├─14495 /usr/bin/php-cgi
             ├─14496 /usr/bin/php-cgi
             ├─14497 /usr/bin/php-cgi
             ├─14498 /usr/bin/php-cgi
             ├─14499 /usr/bin/php-cgi
             ├─14500 /usr/bin/php-cgi
             ├─14501 /usr/bin/php-cgi
             ├─14502 /usr/bin/php-cgi
             ├─14503 /usr/bin/php-cgi
             ├─14504 /usr/bin/php-cgi
             ├─14505 /usr/bin/php-cgi
             ├─14506 /usr/bin/php-cgi
             ├─14507 /usr/bin/php-cgi
             ├─14508 /usr/bin/php-cgi
             ├─14509 /usr/bin/php-cgi
             ├─14510 /usr/bin/php-cgi
root@srv2:~#
root@srv2:~#
root@srv2:~# systemctl stop spawn-fcgi
root@srv2:~# systemctl stop apache2.service

```
## 3. Доработать unit-файл Nginx (nginx.service) для запуска нескольких инстансов сервера с разными конфигурационными файлами одновременно.
```
root@srv2:/#
root@srv2:/#
root@srv2:/#
root@srv2:/#
root@srv2:/#
root@srv2:/#
root@srv2:/# cd /etc/nginx/
root@srv2:/etc/nginx# ls
conf.d          koi-win            nginx-first.conf   sites-enabled
default.rez     mime.types         nginx-second.conf  snippets
etc             modules-available  nginx.tar          uwsgi_params
fastcgi.conf    modules-enabled    proxy_params       win-utf
fastcgi_params  nginx.conf         scgi_params
koi-utf         nginx.conf.org     sites-available
root@srv2:/etc/nginx# cd sites-enabled/
root@srv2:/etc/nginx/sites-enabled# ls -l
total 0
lrwxrwxrwx 1 root root 34 Aug  9 15:32 default -> /etc/nginx/sites-available/default
root@srv2:/etc/nginx/sites-enabled# rm default
root@srv2:/etc/nginx/sites-enabled# cd ..
root@srv2:/etc/nginx# rm nginx-first.conf nginx-second.conf
root@srv2:/etc/nginx# cp nginx.conf nginx-first.conf
root@srv2:/etc/nginx# cp nginx.conf nginx-second.conf
root@srv2:/etc/nginx# nano nginx-first.conf
root@srv2:/etc/nginx# nano nginx-second.conf
root@srv2:/etc/nginx# vi /etc/systemd/system/nginx@.service
root@srv2:/etc/nginx# cd /var/www/html/
root@srv2:/var/www/html# cp index.nginx-debian.html index9001.html
root@srv2:/var/www/html# cp index.nginx-debian.html index9002.html
root@srv2:/var/www/html# nano index9001.html
root@srv2:/var/www/html# nano index9002.html
```
> само описание сервиса-шаблона
<img width="804" height="637" alt="image" src="https://github.com/user-attachments/assets/df4faea1-9354-430e-9e76-08295417dd1d" />
> первая конфигурация
<img width="806" height="639" alt="image" src="https://github.com/user-attachments/assets/46c5d7aa-4659-4a53-b521-35b02fd637d0" />
> вторая конфигурация
<img width="799" height="638" alt="image" src="https://github.com/user-attachments/assets/9b1ce040-6446-47f3-8ebe-1c1da8f3965b" />

```
root@srv2:/var/www/html#
root@srv2:/var/www/html#
root@srv2:/var/www/html#
root@srv2:/var/www/html#
root@srv2:/var/www/html# systemctl start nginx@first.service
root@srv2:/var/www/html# systemctl start nginx@second.service
root@srv2:/var/www/html# systemctl status nginx@second.service
● nginx@second.service - A high performance web server and a reverse proxy server
     Loaded: loaded (/etc/systemd/system/nginx@.service; disabled; preset: enabled)
     Active: active (running) since Sun 2026-08-09 16:24:47 UTC; 3min 3s ago
       Docs: man:nginx(8)
    Process: 5910 ExecStartPre=/usr/sbin/nginx -t -c /etc/nginx/nginx-second.conf -q -g daemon on; mast>
    Process: 5911 ExecStart=/usr/sbin/nginx -c /etc/nginx/nginx-second.conf -g daemon on; master_proces>
   Main PID: 5913 (nginx)
      Tasks: 3 (limit: 4601)
     Memory: 2.4M (peak: 2.8M)
        CPU: 23ms
     CGroup: /system.slice/system-nginx.slice/nginx@second.service
             ├─5913 "nginx: master process /usr/sbin/nginx -c /etc/nginx/nginx-second.conf -g daemon on>
             ├─5914 "nginx: worker process"
             └─5915 "nginx: worker process"

Aug 09 16:24:47 srv2 systemd[1]: Starting nginx@second.service - A high performance web server and a re>
Aug 09 16:24:47 srv2 systemd[1]: Started nginx@second.service - A high performance web server and a rev>
root@srv2:/var/www/html# ss -tnulp | grep nginx
tcp   LISTEN 0      511          0.0.0.0:9002       0.0.0.0:*    users:(("nginx",pid=5915,fd=5),("nginx",pid=5914,fd=5),("nginx",pid=5913,fd=5))
tcp   LISTEN 0      511          0.0.0.0:9001       0.0.0.0:*    users:(("nginx",pid=5906,fd=5),("nginx",pid=5905,fd=5),("nginx",pid=5904,fd=5))
tcp   LISTEN 0      511             [::]:9002          [::]:*    users:(("nginx",pid=5915,fd=6),("nginx",pid=5914,fd=6),("nginx",pid=5913,fd=6))
tcp   LISTEN 0      511             [::]:9001          [::]:*    users:(("nginx",pid=5906,fd=6),("nginx",pid=5905,fd=6),("nginx",pid=5904,fd=6))
root@srv2:/var/www/html# ps afx | grep nginx
   5946 pts/2    S+     0:00  |                       \_ grep --color=auto nginx
   5904 ?        Ss     0:00 nginx: master process /usr/sbin/nginx -c /etc/nginx/nginx-first.conf -g daemon on; master_process on;
   5905 ?        S      0:00  \_ nginx: worker process
   5906 ?        S      0:00  \_ nginx: worker process
   5913 ?        Ss     0:00 nginx: master process /usr/sbin/nginx -c /etc/nginx/nginx-second.conf -g daemon on; master_process on;
   5914 ?        S      0:00  \_ nginx: worker process
   5915 ?        S      0:00  \_ nginx: worker process
root@srv2:/var/www/html#

```

