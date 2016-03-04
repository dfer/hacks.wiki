`dpkg-reconfigure tzdata`

`sudo apt-get install htop mc make g++ tcl8.5`

`cd /usr/local`

`wget https://storage.googleapis.com/golang/go1.5.1.linux-amd64.tar.gz`

`tar -xzf go1.5.1.linux-amd64.tar.gz`

`export PATH=$PATH:/usr/local/go/bin`

`export GOPATH=/usr/local/go/gopath`

`nano /etc/profile`

Добавляем в файл 2 строки:

    export PATH=$PATH:/usr/local/go/bin
    export GOPATH=/usr/local/go/gopath
    # Мы может автоматизировать это двумя следующими командами
    echo 'export PATH=$PATH:/usr/local/go/bin' >> /etc/profile
    echo 'export GOPATH=/usr/local/go/gopath' >> /etc/profile
    # Вариант в одну строку
    echo $'export PATH=$PATH:/usr/local/go/bin\nexport GOPATH=/usr/local/go/gopath' >> /etc/profile

`go version`

Установим git

`sudo apt-get install git`

`git config --global user.name "Alexei Zhuravlev"`

`git config --global user.email "serangu@yandex.ru"`

Создаем копию репозитория

`https://serangu@bitbucket.org/serangu/<repo name>.git`

`cd <repo name>`

`go run hello.go`

Ниже показано как установить пакеты необходимые определенной программе(проверить надо ли добавлять путь к GOPATH в файл с путями!):

`go get github.com/julienschmidt/httprouter`

`go get gitlab.com/serangu/hydra`

`go get gopkg.in/redis.v3`

Запуск программы в виде демона:

`nohup ./myfile &`

`sudo chmod +x scan3`

### Установка SSDB:

`wget --no-check-certificate https://github.com/ideawu/ssdb/archive/master.zip`

`unzip master`

`cd ssdb-master`

`make`

Start SSDB as daemon

`./ssdb-server -d ssdb.conf`

Конфигурация SSDB для 512Mb:

    # in MB                
    cache_size: 64        
    # in KB                
    block_size: 32         
    # in MB                
    write_buffer_size: 4  
    # in MB                
    compaction_speed: 1000 
    # yes|no               
    compression: no

Формула для вычисления потребления памяти без сжатия: 

`cache_size + write_buffer_size * 66 + 32`

Формула для вычисления потребления памяти с сжатием:

`cache_size + 10 * write_buffer_size * 66 + 32`

### Установка Redis:

    wget http://download.redis.io/releases/redis-3.0.3.tar.gz
    tar xzf redis-3.0.3.tar.gz
    mv redis-3.0.3 redis
    cd redis
    make
    make test

### Рекурсивная замена текста в файле в linux
    sed -i 's/127.0.0.1/1.0.0.127/g' /usr/local/ssdb-master/ssdb.conf

Меняем 127.0.0.1 на 1.0.0.127 в файле /usr/local/ssdb-master/ssdb.conf