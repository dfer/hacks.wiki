`dpkg-reconfigure tzdata`

`sudo apt-get install htop mc make g++`

`cd /usr/local`

`wget https://storage.googleapis.com/golang/go1.5.linux-amd64.tar.gz`

`tar -xzf go1.5.linux-amd64.tar.gz`

`export PATH=$PATH:/usr/local/go/bin`

`export GOPATH=/usr/local/go/gopath`

`nano /etc/profile`

Добавляем в файл 2 строки:

`export PATH=$PATH:/usr/local/go/bin`

`export GOPATH=/usr/local/go/gopath`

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

`go get gopkg.in/redis.v3`

Запуск программы в виде демона:

`nohup ./myfile &`

Установка SSDB:

`wget --no-check-certificate https://github.com/ideawu/ssdb/archive/master.zip`

`unzip master`

`cd ssdb-master`

`make`

Start SSDB as daemon

`./ssdb-server -d ssdb.conf`