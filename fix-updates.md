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