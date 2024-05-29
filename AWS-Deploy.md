# Deploying Django Apps (using nginx, gunicorn and AWS Cloud)

#### 1. Requirements:

- Django project in Github.
  
- Dimensioned Amazon EC2 instance.
  
- Web server framework (Nginx).
  
- WSGI service (Gunicorn).
  
---

#### 2. Making project ready:

First of all, connect, update instance and install the basic:

```shell
sudo apt-get update && sudo apt-get upgrade -y
sudo apt install python python3-pip django
```

Clone your project repository:

```shell
git clone https://github.com/your-user/your-project-name.git
```

If your project has requirements, install them:

```shell
pip install -r requirements.txt
```

Make some changes in settings.py of your project, or user a .env file with python-decouple on your project:

```python
DEBUG = False
ALLOWED_HOSTS = ['YOUR-DOMAIN']
```

After that, run initial django commands:

```shell
python3 manage.py makemigrations
python3 manage.py migrate
python3 manage.py collectstatic
```
  
---

#### 3. Setting up server:

Install and config Nginx:

```shell
sudo apt install nginx
sudo vi /etc/nginx/sites-enabled/default
```

After opening default file, create or edit lines to look like this:

```textile
index index.html index.html ingex.nginx-debian.html

server_name _:

location / {
    proxy_pass http://0.0.0.0:9000;
}

location /static/ {
    alias /home/ubuntu/YOUR-PROJECT-FOLDER/YOUR-PROJECT-NAME/static/;
}

# ENTER YOUR PROJECT PATH TO YOUR STATIC FOLDER
```

Now, start nginx server:

```shell
sudo service nginx start
```
  
---

#### 4. Setting up Gunicorn and running application:

Install and run this in your project folder:

```shell
cd /home/ubuntu/YOUR-PROJECT-FOLDER
pip install gurnicorn
gunicorn --workers 3 --bind 0.0.0.0:9000 \
YOUR-PROJECT-NAME.wsgi:application 
```

You can use nohup to run in background too.