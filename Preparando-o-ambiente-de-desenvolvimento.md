O tutorial aqui apresentado segue a [documentação oficial do laradock](http://laradock.io/getting-started/) e aborda o básico para rodar esse projeto ou um projeto laravel qualquer. Vale ressaltar que dessa forma, o mesmo ambiente Docker será usado em todos os projetos postos nesse namespace.

### 1 - Faça o clone do laradock

```bash
git clone https://github.com/laradock/laradock
```

### 2 - Copie o `.env`

Há um exemplo do arquivo de configuração que deve ser tomado como exemplo. Para isso utilize o comando:

```bash
cp env-example .env
```

### 3 - Configurar o `.env`

Aqui é onde vai ser definido os softwares necessários para o desenvolvimento do projeto. Eles irão ser referenciadas no `docker-compose.yml`, então se for do seu interesse, pode verificar lá também. Abaixo é exposto o modelo de como o seu .env deve estar:

``` 
### Application Path 
# Se código estará disponivel em `/var/www`.

APPLICATION=../

### PHP Version
PHP_VERSION=71

[...]

### WORKSPACE 
WORKSPACE_INSTALL_XDEBUG=true
WORKSPACE_INSTALL_LDAP=true
WORKSPACE_INSTALL_SOAP=true
WORKSPACE_INSTALL_IMAP=true
WORKSPACE_INSTALL_MONGO=true
WORKSPACE_INSTALL_AMQP=false
WORKSPACE_INSTALL_PHPREDIS=false
WORKSPACE_INSTALL_MSSQL=false
WORKSPACE_INSTALL_NODE=true
WORKSPACE_INSTALL_YARN=false
WORKSPACE_INSTALL_DRUSH=false
WORKSPACE_INSTALL_DRUPAL_CONSOLE=false
WORKSPACE_INSTALL_AEROSPIKE=false
WORKSPACE_INSTALL_V8JS=false
WORKSPACE_COMPOSER_GLOBAL_INSTALL=false
WORKSPACE_INSTALL_WORKSPACE_SSH=false
WORKSPACE_INSTALL_LARAVEL_ENVOY=false
WORKSPACE_INSTALL_LARAVEL_INSTALLER=false
WORKSPACE_INSTALL_DEPLOYER=false
WORKSPACE_INSTALL_LINUXBREW=false
WORKSPACE_INSTALL_MC=false
WORKSPACE_INSTALL_SYMFONY=false
WORKSPACE_INSTALL_PYTHON=false
WORKSPACE_INSTALL_IMAGE_OPTIMIZERS=false
WORKSPACE_INSTALL_IMAGEMAGICK=false
WORKSPACE_INSTALL_TERRAFORM=true
WORKSPACE_INSTALL_DUSK_DEPS=false
WORKSPACE_INSTALL_PG_CLIENT=true
WORKSPACE_INSTALL_SWOOLE=false
WORKSPACE_PUID=1000
WORKSPACE_PGID=1000
WORKSPACE_CHROME_DRIVER_VERSION=2.32
WORKSPACE_NODE_VERSION=stable
WORKSPACE_YARN_VERSION=latest
WORKSPACE_TIMEZONE=UTC
WORKSPACE_SSH_PORT=2222

### PHP_FPM 
PHP_FPM_INSTALL_XDEBUG=true
PHP_FPM_INSTALL_MONGO=true
PHP_FPM_INSTALL_AMQP=false
PHP_FPM_INSTALL_MSSQL=false
PHP_FPM_INSTALL_SOAP=true
PHP_FPM_INSTALL_ZIP_ARCHIVE=false
PHP_FPM_INSTALL_BCMATH=false
PHP_FPM_INSTALL_GMP=false
PHP_FPM_INSTALL_PHPREDIS=true
PHP_FPM_INSTALL_MEMCACHED=true
PHP_FPM_INSTALL_OPCACHE=true
PHP_FPM_INSTALL_EXIF=true
PHP_FPM_INSTALL_AEROSPIKE=false
PHP_FPM_INSTALL_MYSQLI=false
PHP_FPM_INSTALL_PGSQL=true
PHP_FPM_INSTALL_TOKENIZER=true
PHP_FPM_INSTALL_INTL=false
PHP_FPM_INSTALL_GHOSTSCRIPT=false
PHP_FPM_INSTALL_LDAP=true
PHP_FPM_INSTALL_SWOOLE=false
PHP_FPM_INSTALL_IMAGE_OPTIMIZERS=false
PHP_FPM_INSTALL_IMAGEMAGICK=false
PHP_FPM_INSTALL_PG_CLIENT=true
[...]

```

### 4 - Configurar ngix
Dentro do diretório que você baixou, vá até `ngix/sites`. Lá existem alguns exemplos de como podem ser feito o redirecionamento para diferentes projetos de acordo com o domínio. Crie ou edite algum, com a extensão `.conf` (e não `.example.conf`).

Dentro desse novo arquivo, você vai precisar alterar somente duas linhas: `server_name` e `root`. No primeiro você deve colocar o host de sua aplicação (no que você vai conseguir acessar atráves do navegador) e no segundo o mapeamento. Por exemplo, se o sistema for *PROJETO*, o seu arquivo `PROJETO.conf` ficara assim:

```
[...]
    server_name PROJETO.test;
    root /var/www/PROJETO/public;
[...]
```

Lembrando que o diretorio do seu projeto deve estar no mesmo que o laradock, para que o mapeamento seja feito com sucesso, dessa forma:

```
  + laradock
  + PROJETO
     - index.html
```

### 5 - Adicione o hosts

Vá até o `/etc/hosts` na sua máquina local e adicione os hosts que você colocou em `PROJETO.conf`

```
127.0.0.1  PROJETO.test
...
```

### 6 - Construir e rodar ambiente 

Nesse exemplo você verá o NGINX (web server) e o Postgres (banco de dados) 

```bash
docker-compose up -d nginx postgres
```

Mas você pode levantar quantos quantos você quiser

### 7 - Acesse no navegador 

No endereço `http://PROJETO.test` você deverá ver o conteúdo do index. Se isso ocorre, está tudo pronto :)

## Novo por aqui?

Se você pretende criar um novo projeto, é importante prestar atenção em alguns detalhes:

1 - Sempre que você subir seu container utilize o comando `docker-compose exec workspace bash`, para executar outros comandos como compose e gulp

2 - Quando entrar no container workspace, não execute comandos compose como root, em vez disso crie um usuário, por exemplo:

```bash
# criar 
passwd laradock

# logar 
login laradock
```
E lembre sempre de logar, quando subir o workspace novamente

3 - Para criar um novo projeto laravel use:

```bash
composer create-project laravel/laravel NOME-PROJETO
```

## Clonando projeto laravel

Quando você clona um projeto laravel para sua máquina, alguns arquivos/pastas essências para a execução perfeita do projeto não são baixados, como o arquivo `.env` (contem as variáveis de ambiente, que pode mudar de acordo com cada ambiente, por isso não é recomendavél versiona-la) e o diretorio vendor (é onde fica o source code laravel, plugins e outras dependências. Tudo que você usar de terceiros fica aqui). Logo é preciso executar alguns comandos para gerar no seu ambiente.

```bash
composer install

# você deve adaptar o .env para suas necessidades, como o banco de dados (DB_DATABASE, DB_USERNAME, etc)
cp .env.example .env

# gera key unica da sua aplicação, por questões de segurança
php artisan key:generate

# rodar migration
php artisan migrate

# outras dependencias
npm install

# esse código deve ser executado em paralelo ao desenvolvimento, para que assim o frontend funcione corretamente
npm run watch
```