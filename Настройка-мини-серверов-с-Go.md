`dpkg-reconfigure tzdata`

`sudo apt-get install htop mc`

`cd /usr/local`

`wget https://storage.googleapis.com/golang/go1.5.linux-amd64.tar.gz`

`tar -xzf go1.5.linux-amd64.tar.gz`

`export PATH=$PATH:/usr/local/go/bin`

`nano /etc/profile`

Добавляем в файл строку:

`export PATH=$PATH:/usr/local/go/bin`

`go version`

Установим git

`sudo apt-get install git`

`git config --global user.name "Alexei Zhuravlev"`

`git config --global user.email "serangu@yandex.ru"`

Создаем копию репозитория

`https://serangu@bitbucket.org/serangu/<repo name>.git`

`cd <repo name>`

`go run hello.go`

