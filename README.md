# Podkop + SQM/CAKE для OpenWrt

Комплект для **Xiaomi Mi Router AX3000T** с **OpenWrt 25.12.7**, сборка **r33553-be3d18fc70**, ядро **6.12.122**. На других версиях и устройствах установщик не предназначен для использования.

Обе версии экспериментальные. Перед установкой сохраните резервную копию настроек. Установщики скачивают архив с GitHub, проверяют его SHA-256 и удаляют временные файлы. Подписи отдельных APK независимо не проверяются: используется `--allow-untrusted`.

## Обычная версия: Podkop + SQM/CAKE

Podkop 0.7.24, sing-box 1.13.21, SQM и CAKE. [Страница релиза](https://github.com/n7nsk/podkop-openwrt-kit/releases/tag/v0.7.24-sqm-25.12.7).

```sh
wget -O /tmp/podkop-install.sh https://github.com/n7nsk/podkop-openwrt-kit/releases/download/v0.7.24-sqm-25.12.7/install.sh && sh /tmp/podkop-install.sh
```

Установленные пакеты пропускаются по имени; их версии не проверяются и не обновляются.

## Новая версия: Podkop + Gecko + SQM/CAKE

Podkop 0.7.24, sing-box 1.14.10 и исправление интерфейса для ссылок Hysteria2 с Gecko, а также SQM и CAKE. [Страница релиза](https://github.com/n7nsk/podkop-openwrt-kit/releases/tag/v0.7.24-gecko-sqm-25.12.7).

```sh
wget -O /tmp/podkop-install.sh https://github.com/n7nsk/podkop-openwrt-kit/releases/download/v0.7.24-gecko-sqm-25.12.7/install.sh && sh /tmp/podkop-install.sh
```

Связка Gecko проверена на роутере; новый установщик целиком после сброса ещё не тестировался. Он обновляет sing-box 1.13.21 до 1.14.10 и останавливается при обнаружении другой установленной версии. Остальные установленные пакеты пропускаются по имени. После обновления перезапустите Podkop и обновите страницу LuCI через Ctrl+F5. Обновление LuCI Podkop может перезаписать исправление Gecko.

## Настройка

SQM устанавливается, но не включается и не настраивается автоматически. Для нашей сети использовались интерфейс `wan`, `cake`, `piece_of_cake.qos` и 85000 кбит/с в каждом направлении; для другого подключения значения нужно подобрать отдельно.

В комплект не входят подписки или личные настройки. Наши скрипты и документация распространяются под [лицензией MIT](LICENSE), Copyright © 2027 N7nsk. Лицензия MIT не заменяет лицензии включённых сторонних компонентов: [Podkop](https://github.com/itdoginfo/podkop) распространяется под GPL-2.0-or-later; остальные пакеты сохраняют собственные лицензии. Проект не связан с OpenWrt, Podkop или SagerNet.
