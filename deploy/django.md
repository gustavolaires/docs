# --- Deploy Django ---

## Full Version (Django + Gunicorn + Nginx)

### 1. Configurar Security Group

    Inbound Rules
    SSH (port 22) - 0.0.0.0/0
    HTTP (port 80) - 0.0.0.0/0 (HTTP Suporte IP4)
    HTTP (port 80) - ::::0 (HTTP Suporte IP6)
    HTTPS (port 443) - 0.0.0.0/0 (HTTPS Suporte IP4)
    HTTPS (port 443) - ::::0 (HTTPS Suporte IP6)

### 2. Criar Intância aplicando Security Group Criado

### 3. Conectar na instância e executar

Atualizar referência das libs:
> sudo apt-get update

Atualizar as lib:
> sudo apt-get upgrade

Verificar versão do python:
> python3 --version

Instalar o gerenciador de envs Python:
> sudo apt-get install python3-venv

Criar o Virtual Env:
> python3 -m venv venv_name

Ativar Virtual Env:
> source venv_name/bin/activate

Clonar projeto:
> git clone <project_repo_url>

Instalar dependências:
> pip3 install -r requirements.txt

> #### Opção para instalar só o django sem o requirements.txt
> > pip3 install django

Coletar arquivos estátivos do Django:
> python3 manage.py collectstatic

Instalar Ngnix - Servidor Web para Produção:
> sudo apt-get install -y ngnix

Instalar Gunicorn - WSGI (Servidor Django) para Produção:
> pip install gunicorn

Obs*: O Ngix já serve os arquivos estáticos

### 4. Tentar to conectar a instância pelo IP4 público

Tentar obter a tela default do Nginx

### 5. Instalar o Supervisor (Mantém o WEB Server rodando em backgroud)

> sudo apt-get install supervisor

### 6. Configurar o Supervisor

Acessar a pasta de arquivos do supervisor
> cd /etc/supervisor/conf.d/

Criar um arquivo de execução para o Gunicorn
> sudo touch gunicorn.conf

Acessar o arquivo de execução do Gunicorn
> sudo nano gunicorn.conf

Utilizar "(CTRL + O) + Enter" para salvar \
Utilizar "(CTRL + X)" para sair \
Copiar o conteúdo no arquivo de execução do Gunicorn

    [program:gunicorn]
    directory=/home/ubuntu/_project_dir_
    command=/home/ubuntu/_project_dir_/_venv_name_/bin/gunicorn --workers 3 --bind unix:/home/ubuntu/_project_dir_/app.sock core.wsgi:application
    autostart=true
    autorestart=true
    stderr_logfile=/var/log/gunicorn/gunicorn.err.log
    stdout_logfile=/var/log/gunicorn/gunicorn.out.log

    [group:guni]
    programs:gunicorn

Obs**: **core.wsgi.application** é retirado de WSGI_APPLICATION no settings.py
Obs 2**: **core** em **core.wsgi.application** se referete a pasta que está os arquivos wsgi.py e settings.py

Criar pasta dos logs
> sudo mkdir /var/log/gunicorn

Atualizar Supervisor para ler arquivo de execução do Gunicorn
> sudo supervisorctl reread

Atualizar Supervisor executar o Gunicorn em background
> sudo supervisorctl update

Verificar se o processo está rodando
> sudo supervisorctl status

### 6. Configurar o NGINX

Ir até o diretório **/etc/nginx**
> cd /etc/nginx

Acessar o arquivo de execução do Nginx
> sudo nano nginx.conf

Utilizar "(CTRL + O) + Enter" para salvar \
Utilizar "(CTRL + X)" para sair \
Substituir:

    user www-data --> user root;

Ir até o diretório **/etc/nginx/sites-available**

Criar o arquivo de configuração do Django no NGINX
> sudo touch django.conf

Acessar o arquivo de configuração do Django no NGINX
> sudo nano django.conf

Utilizar "(CTRL + O) + Enter" para salvar \
Utilizar "(CTRL + X)" para sair \
Copiar o conteúdo no arquivo configuração do Django no NGINX

    server {
        # to serve it in your domain
        listen 80;
        server_name your_instance_ip_or_domain;
        # server_name example.com;
        

        # location = /favicon.ico { access_log off; log_not_found off; }

        location /static/ {
            root /home/ubuntu/_project_dir_;
        }

        location / {
            include proxy_params;
            proxy_pass http://unix:/home/ubuntu/_project_dir_/app.sock;
            # proxy_pass http://0.0.0.0:8000; # to test application
        }
    }

Verificar se a configuraçãodo Django no NGINX está okey
> sudo nginx -t

Criar um link para o arquivo no diretório **/etc/nginx/sites-enabled**
> sudo ln django.conf /etc/nginx/sites-enabled

Reiniciar o serviço do NGINX
> sudo service nginx restart

**Observação Importante**

    Se na configuração do NGINX for colocado uma barra "/" ao final do endereço do proxy_pass, a definição inicial não é adicionada a chamada da rota.

    Exemplo 1: Usando location /auth com proxy_pass http://localhost:3000
        Ao chamar /auth/url_path
        Redireciona para http://localhost:3000/auth/url_path

    Exemplo 2: Usando location /auth com proxy_pass http://localhost:3000/
        Ao chamar /auth/url_path
        Redireciona para http://localhost:3000/url_path

### 7. Casos de erro

Comandos para atualizar Supervisor
> sudo supervisorctl reread

> sudo supervisorctl update

> sudo supervisorctl restart all

Atualizar as configurações do Nginx
> sudo nginx -s reload

### Extra - Adicionar Variáveis de Ambiente

> touch .env

> echo "VAR_ENV_KEY=var_env_value" >> .env

### Extra - Rodar migrations

> python3 manage.py migrate

### Extra - Criar superuser

> python3 manage.py createsuperuser

### TESTE: Verificar funcionamento da aplicação com Nginx

Após instalação do projeto e configuração do Nginx, rodar projeto manualmente para testar resposta
> python3 manage.py runserver 0.0.0.0:8000

## Lite version (Apenas para pequenos testes)

Obs: Instalar Lib Whitenoise para aplicação fornecer CSS

> sudo apt-get update

> git clone <project_repo_url>

> sudo apt install python3-pip python3-venv -y

> cd project_dir

> python3.e -m venv venv_name

> source venv_name/bin/activate

> pip install -r requirements.txt

> touch .env

> echo "VAR_ENV_KEY=var_env_value" >> .env

> python3 manage.py migrate

> python3 manage.py createsuperuser

> screen -list

> screen -S project_name

> sudo /sbin/iptables -t nat -I PREROUTING -p tcp --dport 80 -j REDIRECT --to-port 8000

> python3 manage.py runserver 0.0.0.0:8000

### Kill Screen

> screen -ls

#### using the SessionID
> screen -XS <session-id> quit
> screen -S 12345 -X quit

#### using the name
> screen -S my_session -X quit
