## Быстрая перезагрузка в Windows

Если есть параллельно-установленная Windows, то можно быстро перезагрузиться в нее, создав ярлык на раб. столе:
1. ПКМ на раб столе
2. "создать значок запуска"
3. имя "Перезагрузка в Windows"
4. команда `/home/user/bin/reboot.sh`
5. значок по вкусу
6. использовать уведомление о запуске
7. создаем каталог /home/user/bin/
8. создаем файл `/home/user/bin/reboot.sh` с содержимым:
```
#!/bin/sh

sudo efibootmgr -n 0004 && sync && systemctl reboot`
```

9. chmod +x /home/user/bin/reboot.sh

8. выполняем команду:

`sed 's,/usr/sbin/arping,/usr/sbin/efibootmgr,' /etc/sudoers.d/arping > /etc/sudoers.d/efibootmgr`