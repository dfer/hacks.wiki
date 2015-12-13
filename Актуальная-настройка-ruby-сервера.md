### Подготовка к установке
    sudo apt-get update
    sudo apt-get upgrade
    Интерактивная установка
    dpkg-reconfigure tzdata
    Установка одной командой
    timedatectl set-timezone Europe/Moscow
    sudo apt-get -y install htop mc make gcc tcl8.5
    sudo apt-get -y install build-essential zlib1g-dev libssl-dev libreadline6-dev libyaml-dev

### Устанавливаем Ruby
    cd /usr/local
    wget http://cache.ruby-lang.org/pub/ruby/2.2/ruby-2.2.3.tar.gz
    tar -xvzf ruby-2.2.3.tar.gz
    mv ruby-2.2.3 ruby
    cd ruby
    ./configure --prefix=/usr/local --disable-install-doc --disable-install-rdoc --disable-install-capi
    make
    make install

### Устанавливаем Redis
    cd ..
    wget http://download.redis.io/releases/redis-3.0.4.tar.gz
    tar xzf redis-3.0.4.tar.gz
    mv redis-3.0.4 redis
    cd redis
    make
    make test

### Создаем папку под проект и копируем необходимые файлы
    cd ..
    mkdir <project_name>
    cd <project_name>

### Ставим необходимые gems
При установке руби уже будут установлены rubygems и некоторые gems. Нам необходимо доустановить необходимые:

Установка без документации --no-rdoc --no-ri

    gem install thin sinatra redis --no-rdoc --no-ri