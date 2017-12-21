# Issue 26:  Configuración Django con S3 

Fuentes:
* https://www.caktusgroup.com/blog/2014/11/10/Using-Amazon-S3-to-store-your-Django-sites-static-and-media-files/
* https://docs.docker.com/compose/environment-variables/

Se agregan paquetes necesarios a los requerimientos, se reconstruye la imagen y re-levantan los contenedores.

```
[root@grupo07-m1 compose-test]# cat requirements.txt 
 Django>=1.8,<2.0
 psycopg2
 django-storages
 boto3
[root@grupo07-m1 compose-test]# docker-compose build
[root@grupo07-m1 compose-test]# docker-compose down
[root@grupo07-m1 compose-test]# docker-compose up -d
```

En `settings.py` se agrega el paquete `storages` a `INSTALLED_APPS`.

```
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'storages',
]
```

Además se agrega configuración adicional para el paquete `storages`. Se obtienen las llaves de acceso de las variables de entorno, modificando el `docker-compose.yml` para cargar variables de entorno desde un archivo `.env`.

```
AWS_STORAGE_BUCKET_NAME = 'grupo07.mosorio.me'
AWS_S3_REGION_NAME = 'us-east-2' 
AWS_ACCESS_KEY_ID = os.getenv("AWS_ACCESS_KEY_ID")
AWS_SECRET_ACCESS_KEY = os.getenv("AWS_SECRET_ACCESS_KEY")
AWS_S3_SECURE_URLS = False

# Tell django-storages the domain to use to refer to static files.
AWS_S3_CUSTOM_DOMAIN = '%s.s3.amazonaws.com' % AWS_STORAGE_BUCKET_NAME

# Tell the staticfiles app to use S3Boto3 storage when writing the collected static files (when
# you run `collectstatic`).
STATICFILES_STORAGE = 'storages.backends.s3boto3.S3Boto3Storage'
```

Finalmente se ejecuta dentro del container `python manage.py collectstatic` para subir los _assets_ a S3, lo cual se verifica [aquí](http://grupo07.mosorio.me.s3.amazonaws.com/).

# Issue 27: Django máquina secundario 

Se instala docker y docker-compose con las imágenes correspondientes en la segunda máquina. Para conectar el django en la segunda máquina con la BD en la primera se modifica el `docker-compose.yml`:
```
version: '3'

services:
  web:
    build: .
    command: python3 manage.py runserver 0.0.0.0:8000
    volumes:
      - .:/code
    ports:
      - "8000:8000"
    env_file:
      - .env
    extra_hosts:
      - "db:10.10.15.248"
```
Y en la primera máquina se autorizan las comunicaciones a través del puerto 5432, sólo en la red privada, y se agrega la conexión a la BD a través de este puerto:
```
version: '3'

services:
  db:
    image: postgres
    environment:
      POSTGRES_DB: django_db
      POSTGRES_USER: app_user
      POSTGRES_PASSWORD: grupo07
    ports:
      - "5432:5432"
  web:
    build: .
    command: python3 manage.py runserver 0.0.0.0:8000
    volumes:
      - .:/code
    ports:
      - "8000:8000"
    depends_on:
      - db
    env_file:
      - .env
```
Se crea el usuario administrador usando `python manage.py createsuperuser`, las credenciales se encuentran en `~/django-credenciales.txt` en ambas máquinas.

# Issue 28: Balanceo de carga

Fuentes:
* http://nginx.org/en/docs/http/load_balancing.html
* https://nginx.org/en/docs/http/ngx_http_upstream_module.htm

## Métodos de balanceo

* **Round-robin**: Las solicitudes a los servidores de aplicación son distribuidas usando el algoritmo Round Robin, es decir hace rotaciones entre los host de manera equitativa.
* **Least Connections**: La siguiente solicitud es enviada al servidor con la menor cantidad de conexiones activas. De este modo los servidores menos saturados son los que reciben nuevas solicitudes.
* **IP hash**: Se usa un hash en función de la dirección IP del cliente para determinar qué servidor se debe seleccionar en la próxima solicitud. De este modo a una dada IP siempre se le asignará el mismo servidor, evitando que los datos asociados a la sesión se dispersen entre muchos servidores. Una desventaja es que sólo funciona con HTTP.
* **Hash**: El servidor al cual se envía la solicitud está determinado no por la IP del cliente, si no que por otra llave definida por este.

El método **IP Hash** es el más conveniente para nuestros propósitos. Dado que debe asegurarse la persistencia de las sesiones, a menos de almacenar las sesiones en una BD relacional o en memoria (como Redis), es necesario usar los métodos Hash o IP Hash para poder asociar a una dada IP siempre el mismo servidor. Hash permite usar llaves alternativas, en base a otros datos, pero como no tenemos otras fuentes de datos en particular IP Hash es la elección.

Con respecto a los parámetros max_fails, slow_start y fail_timeout, tenemos que slow_start no es compatible con ip_hash, por lo que no sera considerado en nuestra configuración. Por otro lado max_fails y fail_timeout, fueron seteados con valores que consideramos razonables, pero es necesario hacer benchmarks para obtener los valores óptimos.

## Procedimiento

Para hacer el balanceo se modifica el archivo `/etc/nginx/sites-enabled/django.conf`:
```
upstream django {
    ip_hash;
    server 127.0.0.1:8000 max_fails=4 fail_timeout=5;
    server 10.10.15.201:8000 max_fails=5 fail_timeout=10;

}

server {
    listen 80;
    server_name django.grupo07.mosorio.me ;

    location / {
        allow all;
        proxy_http_version 1.1;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header Host $http_host;
        proxy_set_header X-Cluster-Client-Ip $remote_addr;
        proxy_pass http://django;
    }
}
```

seguido de `service nginx restart`.