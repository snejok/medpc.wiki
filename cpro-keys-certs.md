# Простая шпаргалка по работе с КриптоПро

## Полезные ссылки

* Проверить свою ЭЦП - https://med.tatar.ru/ecard/CSP
* Вики Альт Линукс - https://www.altlinux.org/%D0%9A%D1%80%D0%B8%D0%BF%D1%82%D0%BE%D0%9F%D1%80%D0%BE

## Полезные команды

Вывести список контейнеров:

`/opt/cprocsp/bin/amd64/csptest -keyset -enum_cont -verifycontext -fqcn`

Перекодировать русские символы:

`/opt/cprocsp/bin/amd64/csptest -keyset -enum_cont -verifycontext -fqcn | iconv -fcp1251`

Выводить уникальный идентификатор, чтобы не мучиться с русский языком:

`/opt/cprocsp/bin/amd64/csptest -keyset -enum_cont -verifycontext -fqcn -machine`

Скопировать контейнер в "реестр":

`/opt/cprocsp/bin/amd64/csptestf -keycopy -contsrc '\\.\Aktiv Co. Rutoken S 00 00\SCARD\rutoken_2ee33d70\0A00\9255' -contdest '\\.\HDIMAGE\my_private_cont`