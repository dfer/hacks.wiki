http://itshaman.ru/articles/11/swap-linux#edit

Создаем файл необходимого размера для swap области, где /home/swap-tmp - это имя и путь файла, а count=1024K его размер, в данном случае - 1024 Мб):
`sudo dd if=/dev/zero of=/home/swap-tmp bs=1024 count=1024K`

Далее производим запись в начало файла системную информацию, которая будет используется ядром системы для работы с файлом подкачки:
`sudo mkswap /home/swap-tmp`

Следующим шагом активируем только что созданный SWAP файл:
`sudo swapon /home/swap-tmp`