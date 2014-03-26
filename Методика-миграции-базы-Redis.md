Шаги как правильно остановить типичную игру и правильно перенести базы Redis.

1. Отключение работников.

<pre><code>cd /daemons
sh stop.sh
</code></pre>

Или в старом варианте:

<pre><code>ruby server_0.rb stop
ruby server_1.rb stop
...
ruby server_cook.rb stop
ruby server_car1.rb stop
</pre></code>

Проверить не остались ли xxx_monitor в htop. Если остались, то добить их командой kill.

2. Отключение nginx.

<pre><code>nginx -s stop</pre></code>

3. Отключение thin-серверов.

<pre><code>killall -7 thin
pidof thin
</pre></code>

4. Остановить cron для улучшения производительности сервера. В crontab -e просто закомментировать вызываемые действия.

5. Запуск файла миграции, заполняющего базу фиктивными значениям для строки-счетчика, чтобы Redis
принудительно скинул данные на диск. Как вариант использовать команду bgsave через src/redis-cli
ruby migrate_0.rb

5. Копирование файла с базой в другую папку.
Кнопкой F5 в папку /logist/old_db

6. Начало миграции.
ruby migrate_1.rb

7. Запуск thin-серверов.
sh rethin.sh

8. Тестирование игры.

8.5. Включение cron

9. Включение nginx.
nginx

10. Запуск работников.
<pre><code>cd /daemons
sh start.sh
</code></pre>

ruby server_0.rb start
ruby server_1.rb start
ruby server_cook.rb start
ruby server_car1.rb start

Затем проверить статус у данных процессов.