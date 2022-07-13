# Подключение по OpenVPN (например для РНД - Единое окно для ввода пациентов на учет в наркологическом кабинете)

Например, у нас уже есть на руках файл `client-47.ovpn`.

1.  внутри этого файла комментируем строки
`status ...`
`log ....`

2. меняем расширение с `.ovpn` на `.conf`
3. под пользователем root кладем этот файл в `/etc/openvpn/client/`
4. в этом же каталоге создаем текстовый файл `proxy-auth.txt`, в нем две строки, первая логин от `i.tatar.ru` в формате GOVTATAR\myuser, вторая пароль
5. `systemctl enable openvpn-client@client-47`
6. `systemctl start openvpn-client@client-47`
7. не забываем добавить адрес сервера в [[исключения прокси|https://github.com/snejok/medpc/wiki/first-start]] и перезагрузиться
8. открываем в браузере `http://192.168.250.1/`

Отлаживать можно так:
1. `journalctl -fl -u openvpn-client@client-47 &`
2. `systemctl restart openvpn-client@client-47`

Либо еще проще:
1. `systemctl stop openvpn-client@client-47`
2. `cd /etc/openvpn/client/`
3. `openvpn openvpn-client.conf`
 