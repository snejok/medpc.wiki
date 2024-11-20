# Первое включение

При первом включении необходимо обеспечить сеть и наличие доступа к сети ГИСТ, чтобы Linux подтянул исправления/обновления. Длительность обновления 5-10 мин. После чего можно переходить к настройке Proxy.

## Настройка Proxy

Пуск -> Настройки -> Центр управления системой -> Сеть -> Настройки proxy

Необходимо прописать:
```
Прокси-сервер: i.tatar.ru
Порт: 8080
Учетная запись: govtatar\ваш-пользователь
Пароль: ваш пароль (при нажатии ПРИМЕНИТЬ он исчезнет из поля, но сохранится как надо)
Не использовать прокси для: *.tatar, 10.0.0.0/8, *.tatar.ru, *.tatarstan.ru, qms-web.rkbrt.ru, *.egisz.rosminzdrav.ru
```
:warning: :warning: :warning: :warning: :warning: :warning: :warning: :warning: :warning: :warning: :warning: :warning: :warning: :warning:

Для применения настроек прокси необходимо **перезагрузиться**

:warning: :warning: :warning: :warning: :warning: :warning: :warning: :warning: :warning: :warning: :warning: :warning: :warning: :warning:

## Firefox

Если планируется использовать Firefox, то в окошке запроса логина и пароля внутри Firefox необходимо вводить учетную запись прокси в таком формате: ```super.user@govtatar```