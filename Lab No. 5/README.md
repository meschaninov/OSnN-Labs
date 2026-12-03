# Лабораторная работа № 5. Комплексная работа: сеть, веб-сервер, NFS, Samba, мониторинг

Студент: Мещанинов А.А.
Группа: ИС-25

## Цель работы

Связать две виртуальные машины в одну сеть, настроить на одной из них веб-сервер, NFS и Samba, проверить их работу со второй машины, проанализировать сетевой трафик и нагрузку на систему.

Используются две ВМ с Debian 13:

| ВМ            | Имя    | IP во внутренней сети |
| ------------- | ------ | --------------------- |
| debian-server | server | 192.168.50.10         |
| debian-client | client | 192.168.50.20         |

Вторая ВМ сделана клонированием первой. Все команды выполнялись от имени root.

---

## Задание 1. Настройка сети для двух виртуальных машин

### Внутренняя сеть

У каждой ВМ два сетевых адаптера: Адаптер 1 - NAT (выход в интернет), Адаптер 2 - **Внутренняя сеть** `intnet`. Через внутреннюю сеть машины видят друг друга.

![Адаптер 2 сервера](images/01-server-adapter2.png)

![Адаптер 2 клиента](images/02-client-adapter2.png)

### Статические адреса

В системе внутренняя сеть видна как интерфейс `enp0s9`. Имена машин заданы командой `hostnamectl set-hostname server` (и `client`).

В конец `/etc/network/interfaces` на сервере добавлено:

```
auto enp0s9
iface enp0s9 inet static
    address 192.168.50.10/24
```

На клиенте то же самое с адресом `192.168.50.20/24`. Шлюз не указан, так как эта сеть только для связи между ВМ.

![IP сервера](images/03-server-ip.png)

![IP клиента](images/04-client-ip.png)

### Проверка ping

```bash
ping -c 4 192.168.50.10   # с клиента
ping -c 4 192.168.50.20   # с сервера
```

Все пакеты дошли, потерь нет.

![Ping с клиента на сервер](images/05-ping-client-to-server.png)

![Ping с сервера на клиент](images/06-ping-server-to-client.png)

### SSH с одной машины на другую

```bash
ssh user@192.168.50.10
```

С клиента выполнен вход на сервер, приглашение сменилось на `user@server`.

![SSH](images/07-ssh-client-to-server.png)

### Файрвол

UFW уже настроен в лабораторной № 4: разрешены SSH, HTTP и HTTPS, ping UFW пропускает по умолчанию. Дополнительно на сервере разрешён весь трафик из внутренней сети (нужен для NFS и Samba):

```bash
ufw allow from 192.168.50.0/24
```

![UFW](images/08-ufw.png)

---

## Задание 2. Настройка веб-сервера и клиента

### Установка nginx

Apache из лабораторной № 3 занимает порт 80, поэтому он отключён, а вместо него установлен nginx:

```bash
systemctl disable --now apache2
apt install nginx
systemctl status nginx
```

Из cron удалена строка с ежедневным перезапуском Apache.

![nginx](images/09-nginx-status.png)

### HTML-страница

Файл `/var/www/html/index.html`:

```html
<html>
  <head>
    <title>Test Page</title>
  </head>
  <body>
    <h1>Hello from Debian!</h1>
  </body>
</html>
```

### Проверка с клиента

```bash
curl http://192.168.50.10
```

![curl по IP](images/10-curl-ip.png)

### Доступ по имени через /etc/hosts

На клиенте в `/etc/hosts` добавлена строка:

```
192.168.50.10   server web.lab
```

```bash
curl http://web.lab
```

![curl по имени](images/11-hosts-curl-name.png)

---

## Задание 3. Настройка NFS-сервера

### Сервер

```bash
apt install nfs-kernel-server
mkdir -p /srv/nfs/share
chown nobody:nogroup /srv/nfs/share
chmod 777 /srv/nfs/share
```

Строка в `/etc/exports`:

```
/srv/nfs/share 192.168.50.20(rw,sync,no_subtree_check)
```

- `rw` - чтение и запись;
- `sync` - данные записываются на диск сразу;
- `no_subtree_check` - отключает лишнюю проверку подкаталогов.

```bash
exportfs -ra
systemctl restart nfs-kernel-server
exportfs -v
```

![exports](images/12-nfs-exports.png)

### Клиент

```bash
apt install nfs-common
mkdir -p /mnt/nfs/share
mount 192.168.50.10:/srv/nfs/share /mnt/nfs/share
echo "hello from clientt" > /mnt/nfs/share/test.txt
```

![Монтирование на клиенте](images/13-nfs-client-mount.png)

Файл, созданный на клиенте, появился на сервере. Владелец `nobody`: NFS по умолчанию заменяет root клиента на пользователя nobody (`root_squash`).

![Файл на сервере](images/14-nfs-file-on-server.png)

### Постоянное монтирование

В `/etc/fstab` на клиенте добавлена строка:

```
192.168.50.10:/srv/nfs/share  /mnt/nfs/share  nfs  defaults,_netdev,nofail  0  0
```

`_netdev` - монтировать после подключения сети, `nofail` - не останавливать загрузку, если сервер недоступен.

![fstab](images/15-nfs-fstab.png)

### Права через UID/GID

NFS проверяет права по номерам UID и GID. Пользователь admin имеет одинаковый UID 1001 на обеих машинах.

На сервере создана папка, доступная только admin:

```bash
mkdir /srv/nfs/share/admin_only
chown admin:admin /srv/nfs/share/admin_only
chmod 700 /srv/nfs/share/admin_only
```

![Сервер](images/16-nfs-uid-server.png)

На клиенте admin может создать файл, а user1 получает «Отказано в доступе»:

```bash
su - admin -c "touch /mnt/nfs/share/admin_only/a.txt"
su - user1 -c "touch /mnt/nfs/share/admin_only/b.txt"
```

![Клиент](images/17-nfs-uid-client.png)

---

## Задание 4. Настройка Samba-сервера

### Сервер

```bash
apt install samba
mkdir /home/admin/shared
chown admin:developers /home/admin/shared
chmod 770 /home/admin/shared
```

Группа `developers` (admin и user1 из лабораторной № 2), чтобы писать в папку могли оба пользователя из `valid users`.

В конец `/etc/samba/smb.conf` добавлено:

```
[shared]
path = /home/admin/shared
valid users = admin, user1
read only = no
hosts allow = 192.168.50.0/24 127.0.0.1
```

`hosts allow` - доступ только из внутренней сети и с самого сервера.

У Samba свои пароли:

```bash
smbpasswd -a admin
smbpasswd -a user1
testparm -s
systemctl restart smbd
```

![Samba](images/18-samba-config.png)

### Подключение с клиента

```bash
apt install smbclient
smbclient //server/shared -U admin
```

Внутри: `put /etc/hostname from_client.txt` - загрузка файла, `ls` - список файлов.

![smbclient](images/19-smbclient.png)

Файл появился на сервере:

![Файл на сервере](images/20-samba-file-on-server.png)

---

## Задание 5. Мониторинг сетевой активности

```bash
apt install tcpdump
tcpdump -i enp0s9
```

Во время работы tcpdump с клиента выполнен `curl http://web.lab`. Видно установку TCP-соединения (флаги `S`, `S.`), запрос `GET /`, ответ `HTTP/1.1 200 OK` и закрытие соединения (`F.`). Также попали ARP-запросы и NFS-трафик.

![tcpdump](images/21-tcpdump-live.png)

Сохранение пакетов в файл и чтение из него:

```bash
tcpdump -i enp0s9 -w traffic.pcap
tcpdump -n -r traffic.pcap
```

`-w` - записать в файл, `-r` - прочитать из файла, `-n` - не переводить IP-адреса в имена.

![Запись в файл](images/22-tcpdump-write.png)

![Чтение из файла](images/23-tcpdump-read.png)

---

## Задание 6. Использование top

```bash
top
```

- `load average` - средняя нагрузка за 1, 5 и 15 минут;
- `Tasks` - число процессов, в том числе зомби (здесь 0);
- `%Cpu(s)` - загрузка процессора (`id` - простой);
- `MiB Mem` - оперативная память: всего, свободно, занято.

![top](images/24-top.png)

Только процессы nginx:

```bash
top -p $(pgrep -d, nginx)
```

Без нагрузки nginx почти не тратит ресурсы: `%CPU` 0, `%MEM` 0,1-0,2.

![nginx без нагрузки](images/25-top-nginx.png)

Нагрузка создана с помощью Apache Benchmark:

```bash
ab -n 2000000 -c 10 http://localhost/
```

`-n` - всего запросов, `-c` - одновременных запросов. Во время нагрузки рабочие процессы nginx используют около 30 % процессора, растёт `load average`.

![nginx под нагрузкой](images/26-top-nginx-load.png)

Результат ab: около 57 800 запросов в секунду, ошибок нет.

![Результат ab](images/27-ab-result.png)

---

## Вывод

Две виртуальные машины объединены во внутреннюю сеть со статическими адресами, проверены ping и SSH между ними. На сервере настроены nginx, NFS и Samba, их работа проверена с клиента. NFS подключается автоматически через fstab, права разграничены по UID. С помощью tcpdump проанализирован трафик между машинами, с помощью top - использование ресурсов nginx под нагрузкой.
