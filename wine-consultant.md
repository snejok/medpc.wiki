# Запуск Консультант+ внутри WINE

1. На сервере Консультант Плюс открыть общий доступ к папке ConsPlus;

2. На ПК с AltLinux:

2.1. В терминале от имени root:

Добавить в файл `/etc/auto.tab` строку с настройками подключения к папке на сервере:

`cons	-fstype=cifs,username=ИМЯ_ПОЛЬЗОВАТЕЛЯ,credentials=/etc/auto.smb.auth,noperm	://IP_СЕРВЕРА/ConsPlus`

Создать файл `/etc/auto.smb.auth` с параметрами подключения к папке ConsPlus на сервере:
```
username=user1
password=PaSsWoRd
domain=DOMAIN_NAME (если домен не используется, укажите workgroup или имя вашей рабочей группы)
```

Запустите сервер autofs:
```
chkconfig autofs on
service autofs start
```

2.2. От имени user

Открыть `winecfg`. Вкладка «Диски»

Добавить диск, выбрать букву диска (в примере будет `K:`), указать путь `/mnt/auto/cons` (где `cons` – имя папки, заданное в файле `/etc/auto.tab` на этапе 2.1).

Нажать кнопку «Дополнительно», выбрать тип диска «Сетевой диск».

Закрыть winecfg

В терминале от имени user:
```
cd ~/.wine/dosdevices/k\:
wine cons.exe /LINUX /yes
```

Откроется Консультант Плюс.

![image](https://user-images.githubusercontent.com/812341/65700472-71be9400-e088-11e9-91cc-9684e06c493c.png)

Не закрывая это окно, открыть на сервере (или любой другой машине) Консультант Плюс с ярлыка с ключом `/adm`:

![image](https://user-images.githubusercontent.com/812341/65700533-8569fa80-e088-11e9-8bd0-5a50d2afc55f.png)

В этом Консультанте перейти в меню (три полоски слева наверху) -> Сервис -> Регистрация станций. По окончании синхронизации, на клиентской машине откроется Консультант.

Закрыть Консультант

Отредактировать ярлык ConsultanPlus на рабочем столе AltLinux, добавив в ключи `/LINUX /yes`:

![image](https://user-images.githubusercontent.com/812341/65700588-9581da00-e088-11e9-8577-a7357a17efbf.png)

Консультант установлен