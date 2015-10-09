### Подготовка к установке
    sudo apt-get update
    sudo apt-get upgrade
    dpkg-reconfigure tzdata
    sudo apt-get -y install htop mc make gcc tcl8.5
    sudo apt-get -y install build-essential zlib1g-dev libssl-dev libreadline6-dev libyaml-dev

### Устанавливаем Ruby
    cd /usr/local
    wget http://cache.ruby-lang.org/pub/ruby/2.2/ruby-2.2.3.tar.gz
    tar -xvzf ruby-2.2.3.tar.gz
    mv ruby-2.2.3 ruby
    cd ruby
    ./configure --prefix=/usr/local
    make
    make install

### Устанавливаем Redis
