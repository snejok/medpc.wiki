# Если прошивка склонирована с другого ПК

Рекомендуется заливать на ПК "чистую" прошивку по этой [[инструкции|https://github.com/snejok/medpc/wiki/linux-restore]], а не клонировать ее с другого ПК, потому что прошивка при первом включении:
1. Генерирует свой `hostname` на основе MAC-адреса сетевой карты;
2. Генерирует уникальные ключи для [[системы управления|https://ru.wikipedia.org/wiki/SaltStack]];
3. Следственно при клонировании ключи станут не уникальными;

Исправление после клонирования прошивки с другого ПК (команды от пользователя root):
```
systemctl stop salt-minion
rm -rfv /etc/salt/pki/minion/*
echo > /etc/salt/minion_id
sed 's/^HOSTNAME=.*/HOSTNAME=localhost.localdomain/' -i /etc/sysconfig/network
reboot (перезагружаем ПК)
```

# Проблемы с доступом к [[системе управления|https://ru.wikipedia.org/wiki/SaltStack]]:

1. С ПК не резолвится ДНС-имя `config.medtatar`, как проверить и какой результат должен быть:
```
# nslookup config.medtatar
Server:         127.0.0.1
Address:        127.0.0.1#53

Non-authoritative answer:
Name:   config.medtatar
Address: 10.196.1.132
```

2. Фаерволл блочит TCP трафик на порты 4505 и 4506 к серверу 10.196.1.132, как проверить и какой результат должен быть:
```
# telnet 10.196.1.132 4505
Trying 10.196.1.132...
Connected to 10.196.1.132.
Escape character is '^]'.
```