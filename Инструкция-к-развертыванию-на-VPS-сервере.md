# Аренда сервера
Предварительно необходимо арендовать VPS сервер с операционной системой Ubuntu не ниже версии 22.04 с публичным IP адресом для доступа по SSH. Подключитесь к серверу по SSH и приступайте к настройке и развертыванию веб-приложения.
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
> pip install wheel
> pip install -r requirements.txt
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