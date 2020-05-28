# APACHE2

## Instalar sendfile
```
$ sudo apt install libapache2-mod-xsendfile
$ sudo a2enmod xsendfile
```

## config.php
  $CFG->xsendfile = 'X-Sendfile'; 


## sendfile-educar.conf
en /etc/apache2/conf-available
```
XSendFile on
XSendFilePath /var/www/moodledata
<Directory /var/www/moodledata>
     Order Deny,Allow
     Allow from all
</Directory>
```

```
$ a2enconf sendfile-educar.con
```

* Reiniciar apache2 (o reload)
* Vaciar cache


# NGINX
https://snapdev.net/2015/09/15/move-from-apache-to-nginx-for-moodle-site/

## config.php 

```
$CFG->xsendfile = 'X-Accel-Redirect';     // Nginx {@see http://wiki.nginx.org/XSendfile}
// If your X-Sendfile implementation (usually Nginx) uses directory aliases specify them
// in the following array setting:
$CFG->xsendfilealiases = array(
         '/dataroot/' => $CFG->dataroot,
         '/cachedir/' => '/var/www/moodledata/cache',    // for custom $CFG->cachedir locations
        '/localcachedir/' => '/var/moodledata/local/cache',    // for custom $CFG->localcachedir locations
        '/tempdir/'  => '/var/www/moodledata/temp',     // for custom $CFG->tempdir locations
        '/filedir'   => '/var/www/moodledata/filedir',  // for custom $CFG->filedir locations
     );

```
## docker-compose.yml
Añadir volumen
```
services:
  web:
   
    volumes:
   
      - ./moodle-data:/var/www/moodledata:ro
```

## añadimos a /etc/nginx/conf.d/default.conf
```
    location /dataroot/ {
    internal;
    alias /var/www/moodledata/; # ensure the path ends with /
    }

    location /cachedir/ {
    internal;
    alias /var/www/moodledata/cache/; # ensure the path ends with /
    }

    location /localcachedir/ {
    internal;
    alias /var/www/moodledata/localcache/; # ensure the path ends with /
    }

    location /tempdir/ {
    internal;
    alias /var/www/moodledata/temp/; # ensure the path ends with /
    }

    location /filedir/ {
    internal;
    alias /var/www/moodledata/filedir/; # ensure the path ends with /
    }
```

