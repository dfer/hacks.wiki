Пришлось помучиться с установкой на серверах. Вот какие шаги я предпринял:

* `sudo apt-get update`

`sudo apt-get install imagemagick --fix-missing`

Источник - https://help.ubuntu.com/community/ImageMagick

* `sudo apt-get install libmagick9-dev`

* Для убунты начиная с версии 13, необходимо использовать следующую команду
`sudo apt-get install libmagickwand-dev`

Источник - http://superuser.com/questions/163818/how-to-install-rmagick-on-ubuntu-10-04

* `gem install rmagick`