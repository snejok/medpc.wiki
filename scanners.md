## 04b8:0142 Seiko Epson Corp. GT-F730 [GT-S630/Perfection V33/V330 Photo]

1. На странице http://download.ebz.epson.net/dsc/search/01/search/?OSC=LX вводим в поиске `V330`

2. Скачиваем `rpm - 64bit`

3. Через MC (Midnight Commander) распаковываем в корень "/" RPM'ки из каталогов `core, data, plugin`

4. `grep '^epkowa' /etc/sane.d/dll.conf || echo epkowa >> /etc/sane.d/dll.conf`

5. Выполняем в консоли от root'а:
```
STATE_DIR=/var/lib/iscan-data
VERSION=1.39.1-2
PATH=/usr/lib/iscan-data:$PATH
make-policy-file --force --quiet --mode udev \
    --registry $STATE_DIR/clean-files --pkg-vers "$VERSION" || true
if type xsltproc &> /dev/null; then
    make-policy-file --force --quiet --mode fdi \
        --registry $STATE_DIR/clean-files --pkg-vers "$VERSION" || true
    udevadm control --reload_rules >/dev/null 2>&1 || true
fi
udevadm hwdb --update
```

6. `iscan-registry --add interpreter usb 0x04b8 0x0142 /usr/lib64/esci/libesci-interpreter-perfection-v330 /usr/share/esci/esfwad.bin`