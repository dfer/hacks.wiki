Во время проведения технических работ на серверах, пользователям можно выдавать страницу-заглушку. Сделать это можно с помощью nginx:

<pre><code>server {
        listen 80;
        server_name logist.mobi;
        location / {
                rewrite ^.*$ /work.html;
        }
        location /work.html {
                alias /usr/lib/ruby/1.8/salon/public/work.html;
                expires -1;
        }
}
</code></pre>

Здесь пример приводится для сервера logist.mobi