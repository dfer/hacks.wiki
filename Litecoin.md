Попробовал майнить лайткоины. Вот какие замечания:

Для майнинга с помощью CPU использовал pooler-cpuminer-2.4.5

Майнить можно без установки всей базы о платежах. То есть достаточно установить майнер и запустить его. Кошелек устанавливать не надо.

    sudo apt-get -y install make automake build-essential libcurl4-openssl-dev
    wget http://sourceforge.net/projects/cpuminer/files/pooler-cpuminer-2.4.5.tar.gz
    tar xzf pooler-cpuminer-*.tar.gz
    cd cpuminer-*
    ./configure CFLAGS="-O3"
    make
    make install --- Не ясно обязательная ли это команда???

Майнить можно самостоятельно или использовать пул. Я использовал litecoinpool.org

Команда для запуска майнинга:

`minerd -a scrypt -o litecoinpool.org:3333 -u serangu.1 -p xxx -t 4`

serangu.1 - имя в пуле. Не имя кошелька!

xxx - пароль в пуле. Не пароль от кошелька!

-t 4 - кол-во потоков

Ноутбук с процессором i5-4210H выдает в сумме 33 khash/s с 4 потоков. Инстанс Vscale за 200 рублей выдает 15 khash/s с единственного потока.

Текущий курс лайткоина 3,5 доллара. Курс доллара 65 рублей. 15 khash/s без учета затрат на электричество даст 1 рубль за месяц работы.


