<details close> <summary><h3>👶 Для новичков</h3></summary>

</details>

<details close> <summary><h3>👨‍💻 Для продвинутых пользователей</h3></summary>

## Скачиваем образ
Устанавливаем ISO образ Arch Linux с официального сайта: https://archlinux.org/download/ <br>
Делаем загрузочную флешку с этим образом. Если вы в данный момент находитесь на Windows, можете использовать программу Rufus.<br>
Далее перезагружаем ПК и заходим в БИОС. Там нужно изменить порядок загрузки, поставив нашу флешку самой первой.<br>
В появившемся меню выбираем первый пункт.

## Подключаемся к wifi
```shell
iwctl
device list
station ваше_устройство scan
station ваше_устройство get-networks
station ваше_устройство connect SSID_вашей_WIFI_сети
ping google.com
```

## Устанавливаем шрифт поддерживающий кириллицу
```
setfont cyr-sun16
```

</details>