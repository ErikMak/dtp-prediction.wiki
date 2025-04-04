# Аренда сервера
Предварительно необходимо арендовать VPS сервер с операционной системой Ubuntu не ниже версии 22.04 с публичным IP адресом для доступа по SSH. Подключитесь к серверу по SSH и приступайте к настройке и развертыванию приложения.
# Создание пользователя
## 1. Создание пользователя rcadmin
```bash
> sudo adduser rcadmin
Enter new UNIX password:
Retype new UNIX password:
passwd: password updated successfully
```
Введите пароль для пользователя, остальные поля оставьте пустыми нажатием ENTER
```bash
Changing the user information for 8host
Enter the new value, or press ENTER for the default
Full Name []:
Room Number []:
Work Phone []:
Home Phone []:
Other []:
Is the information correct? [Y/n]
```
## 2. Добавление пользователя в группу sudo
```bash
> sudo usermod -aG sudo rcadmin
```
## 3. Проверка
```bash
> su - rcadmin
> sudo ls -la /root
```
# Клонирование репозитория
Предварительно установите git
```bash
> sudo apt install git
```
И клонируйте репозиторий в директорию пользователя
```bash
> sudo git clone https://github.com/ErikMak/dtp-prediction.git
```
# Установка зависимостей
## 1. Установка виртуальной среды Python
```bash
> sudo apt update
> sudo apt install python3-venv
```
## 2. Создание виртуальной среды
```bash
> python3 -m venv venv
```
Вход в виртуальную среду
```bash
> source ~/venv/bin/activate
```
Выход из виртуальной среды
```bash
> deactivate
```
## 3. Установка зависимостей Python
Войдите в виртуальную среду в директории `dtp-prediction/api` и выполните команду:
```bash
(venv) > pip install wheel
(venv) > pip install -r requirements.txt
```
## 4. Разархивирование данных
Установите p7zip для распаковки архивов .7z
```bash
> sudo apt install p7zip-full
```
Перейдите в директорию `dtp-prediction/api` и выполните команды 
```bash
> sudo mkdir res
> sudo mv ./res.7z ./res
> cd res
> sudo 7za x res.7z
```
# Выдача прав
```bash
> sudo chown -R root:www-data -R ~/dtp-prediction
> sudo chmod -R 777 ~/dtp-prediction
```
# Настройка Gunicorn
## 1. Установка Gunicorn
Войдите в виртуальную среду в директории `dtp-prediction/api` и выполните команду:
```bash
(venv) > pip install gunicorn
```
## 2. Конфигурация
Создайте и заполните конфигурационный файл
```bash
> sudo nano /etc/systemd/system/fastapi_demo.service
```
Скопируйте следующий код:
```service
[Unit]
Description=Gunicorn Daemon for FastAPI Demo Application
After=network.target

[Service]
User=rcadmin
Group=rcadmin
WorkingDirectory=/home/rcadmin/dtp-prediction/api
ExecStart=/home/rcadmin/venv/bin/gunicorn --worker-class=gevent --worker-connections=1000 -w 2 -k uvicorn.workers.UvicornWorker --timeout 1000 -b 0.0.0.0:8000 api:app

[Install]
WantedBy=multi-user.target
```
## 3. Включите сервис
```bash
> sudo systemctl start fastapi_demo
> sudo systemctl enable fastapi_demo
```
Проверьте статус сервиса
```bash
> sudo systemctl status fastapi_demo
```
# Реверс проксирование через Nginx
## 1. Установка nginx
Предварительно установите nginx
```bash
> sudo apt update
> sudo apt install nginx
```
## 2. Редактирование конфигурации
Перейдите в директорию `/etc/nginx/sites-available` и откройте конфиг `default`
```bash
> nano default
```
Добавьте следующую настройку для сервера:
```
server {
     listen 80;
     server_name your_domain www.your_domain;

     location /dtp-prediction/ {
                proxy_pass http://127.0.0.1:8000/;
                proxy_set_header Host $host;
                proxy_set_header X-Real-IP $remote_addr;
                proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
                proxy_set_header X-Forwarded-Proto $scheme;
     }
}
```
Перезагрузите nginx
```bash
> sudo systemctl reload nginx
```
Для проверки работоспособности сервиса отправьте запросы, запросы должны полностью и правильно обрабатываться 