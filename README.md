# linux_kernel_update
Обновление ядра системы.

1) **Подключаемся по ssh к созданной виртуальной машине.**
```
ssh username@192.168.0.1
```

2) **Проверяем текущую версию ядра и архитектуру процессора.**
Текущую версию ядра узнаем командой:
```
uname -r
```
Ответ должен быть примерно такой
```
6.8.0-124-generic
```

Текущий тип процессора узнаем командой:
```
uname -p
```
В нашем случае вывод такой:
```
x86_64
```
3) **Скачиваем нужную нам версию ядра.**
- Через браузер заходим в [репозиторий](https://kernel.ubuntu.com/mainline)  и смотрим какие новые версии ядер есть.
На данный момент самая свежая версия ядра `7.1.2`
Исходя из ранее выясненного типа процессора выбираем архитектуру `amd64`
- Создаем папку и сразу переходим в нее:
```
mkdir kernel && cd kernel
```
- Далее с помощью wget скачиваем туда необходимые нам файлы следующими командами:
```
wget https://kernel.ubuntu.com/mainline/v7.1.2/amd64/linux-headers-7.1.2-070102-generic_7.1.2-070102.202606271039_amd64.deb
```

```
wget https://kernel.ubuntu.com/mainline/v7.1.2/amd64/linux-headers-7.1.2-070102_7.1.2-070102.202606271039_all.deb
```

```
wget https://kernel.ubuntu.com/mainline/v7.1.2/amd64/linux-image-unsigned-7.1.2-070102-generic_7.1.2-070102.202606271039_amd64.deb
```

```
wget https://kernel.ubuntu.com/mainline/v7.1.2/amd64/linux-modules-7.1.2-070102-generic_7.1.2-070102.202606271039_amd64.deb
```

4) **Смотрим какие ядра уже установлены на данный момент.**
Сделать это можно посмотрев список файлов в каталоге `/boot`
```
ls -al /boot
```
Вывод должен быть примерно таким:
```
total 98640
drwxr-xr-x  4 root root     4096 Jun 30 16:23 .
drwxr-xr-x 23 root root     4096 Jun 30 16:18 ..
-rw-r--r--  1 root root   287605 May 26 09:55 config-6.8.0-124-generic
drwxr-xr-x  5 root root     4096 Jun 30 16:19 grub
lrwxrwxrwx  1 root root       28 Jun 30 16:18 initrd.img -> initrd.img-6.8.0-124-generic
-rw-r--r--  1 root root 76517082 Jun 30 16:23 initrd.img-6.8.0-124-generic
lrwxrwxrwx  1 root root       28 Jun 30 16:18 initrd.img.old -> initrd.img-6.8.0-124-generic
drwx------  2 root root    16384 Jun 30 16:12 lost+found
-rw-------  1 root root  9127114 May 26 09:55 System.map-6.8.0-124-generic
lrwxrwxrwx  1 root root       25 Jun 30 16:18 vmlinuz -> vmlinuz-6.8.0-124-generic
-rw-------  1 root root 15038856 May 26 10:11 vmlinuz-6.8.0-124-generic
lrwxrwxrwx  1 root root       25 Jun 30 16:18 vmlinuz.old -> vmlinuz-6.8.0-124-generic

```
5) **Устанавливаем все из папки со скачанными пакетами**
```
dpkg -i *.deb
```
После установки можем проверить изменились файлы в папке `/boot`
```
ls -al /boot
```
Проверяем что в папке `/boot` появились новые файлы:
```
ls -al /boot
```
В нашем случае мы видим что добавились файлы версии `7.1.2`:
```
total 207440
drwxr-xr-x  4 root root     4096 Jul  2 07:03 .
drwxr-xr-x 23 root root     4096 Jun 30 16:18 ..
-rw-r--r--  1 root root   287605 May 26 09:55 config-6.8.0-124-generic
-rw-r--r--  1 root root   307299 Jun 27 10:39 config-7.1.2-070102-generic
drwxr-xr-x  5 root root     4096 Jul  2 07:03 grub
lrwxrwxrwx  1 root root       31 Jul  2 07:03 initrd.img -> initrd.img-7.1.2-070102-generic
-rw-r--r--  1 root root 76517082 Jun 30 16:23 initrd.img-6.8.0-124-generic
-rw-r--r--  1 root root 81733890 Jul  2 07:03 initrd.img-7.1.2-070102-generic
lrwxrwxrwx  1 root root       28 Jun 30 16:18 initrd.img.old -> initrd.img-6.8.0-124-generic
drwx------  2 root root    16384 Jun 30 16:12 lost+found
-rw-------  1 root root  9127114 May 26 09:55 System.map-6.8.0-124-generic
-rw-------  1 root root 11899340 Jun 27 10:39 System.map-7.1.2-070102-generic
lrwxrwxrwx  1 root root       28 Jul  2 07:03 vmlinuz -> vmlinuz-7.1.2-070102-generic
-rw-------  1 root root 15038856 May 26 10:11 vmlinuz-6.8.0-124-generic
-rw-------  1 root root 17457664 Jun 27 10:39 vmlinuz-7.1.2-070102-generic
lrwxrwxrwx  1 root root       25 Jun 30 16:18 vmlinuz.old -> vmlinuz-6.8.0-124-generic
```
6) **Перезагружаемся и смотрим результат.**
- Перезапускаем сервер командой:
```
reboot
```
- После перезагрузки смотрим изменилась ли версия командой:
```
uname -r
```
В нашем случае:
```
7.1.2-070102-generic
```

---
**Если требуется, можно назначить новое ядро по умолчанию вручную:**
1) Обновить конфигурацию загрузчика:
```
update-grub
```

2) Выбрать загрузку нового ядра по умолчанию:
```
grub-set-default 0
```
3) Далее перезагружаем нашу виртуальную машину с помощью команды `reboot`
---
**Удаляем ненужную версию ядра**
1) Смотрим список и вычисляем ненужное нам ядро командой:
```
ls -al /boot
```
2) Выбираем из списка например ядро `7.1.2-070102-generic`
3) Ищем его в установленных пакетах командой:
```
apt search 070102-generic
```
Вывод будет примерно следующим:
```
Sorting... Done
Full Text Search... Done
linux-headers-7.1.2-070102-generic/now 7.1.2-070102.202606271039 amd64 [installed,local]
  Linux kernel headers for version 7.1.2

linux-image-unsigned-7.1.2-070102-generic/now 7.1.2-070102.202606271039 amd64 [installed,local]
  Linux kernel image for version 7.1.2

linux-modules-7.1.2-070102-generic/now 7.1.2-070102.202606271039 amd64 [installed,local]
  Linux kernel modules for version 7.1.2

```
4) Далее удаляем все эти пакеты используя команду `apt remove`
Например:
```
apt remove linux-headers-7.1.2-070102-generic
```
5) Обновляем загрузчик и перезагружаемся:
```
update-grub
```

```
reboot
```
6) Проверяем что ядра удалились:
```
uname -r
```

```
ls -al /boot
```

Например:
```
root@servertest:~# uname -r
6.8.0-124-generic
root@servertest:~# ls -al /boot
total 98640
drwxr-xr-x  4 root root     4096 Jul  2 09:16 .
drwxr-xr-x 23 root root     4096 Jun 30 16:18 ..
-rw-r--r--  1 root root   287605 May 26 09:55 config-6.8.0-124-generic
drwxr-xr-x  5 root root     4096 Jul  2 09:17 grub
lrwxrwxrwx  1 root root       28 Jul  2 09:16 initrd.img -> initrd.img-6.8.0-124-generic
-rw-r--r--  1 root root 76517082 Jun 30 16:23 initrd.img-6.8.0-124-generic
lrwxrwxrwx  1 root root       28 Jun 30 16:18 initrd.img.old -> initrd.img-6.8.0-124-generic
drwx------  2 root root    16384 Jun 30 16:12 lost+found
-rw-------  1 root root  9127114 May 26 09:55 System.map-6.8.0-124-generic
lrwxrwxrwx  1 root root       25 Jul  2 09:16 vmlinuz -> vmlinuz-6.8.0-124-generic
-rw-------  1 root root 15038856 May 26 10:11 vmlinuz-6.8.0-124-generic
lrwxrwxrwx  1 root root       25 Jun 30 16:18 vmlinuz.old -> vmlinuz-6.8.0-124-generic

```
