# Configuration NginX

## Fichiers de Configuration

### nginx.conf

```nginx
user  nginx;
worker_processes  auto;

error_log  /var/log/nginx/error.log notice;
pid        /var/run/nginx.pid;


events {
    worker_connections  1024;
}


http {
    include       /etc/nginx/mime.types;
    default_type  application/octet-stream;
    server_tokens off;

    log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
                      '$status $body_bytes_sent "$http_referer" '
                      '"$http_user_agent" "$http_x_forwarded_for"';

    access_log  /var/log/nginx/access.log  main;

    sendfile        on;
    #tcp_nopush     on;

    keepalive_timeout  65;

    #gzip  on;

    include /etc/nginx/conf.d/*.conf;

    client_body_buffer_size 16k;
    client_header_buffer_size 1k;
    client_max_body_size 16M;
    large_client_header_buffers 2 1k;

    add_header X-Frame-Options "SAMEORIGIN";
    add_header X-XSS-Protection "1; mode=block";
}
```

### default.conf

```nginx
server {
    #server_name woodytoys.intern erp.woodytoys.intern;
    root   /home/miguel/projet_webdev/react_code/build;
    server_name  factevis.l2-2.ephec-ti.be;

    # on définit où enregistrer les logs de ce site
    error_log  /etc/nginx/error.log;
    access_log  /etc/nginx/access.log;

    location / {
	limit_except GET HEAD PUT POST DELETE { deny all; }
        index index.html index.htm;
	try_files $uri /index.html;
    }

    if ($http_user_agent ~* LWP::Simple|BBBike|wget) {
            return 403;
    }

    location /api {
        include proxy_params;
        proxy_pass http://localhost:5000;
    }

    #error_page  404              /404.html;
    # redirect server error pages to the static page /50x.html
    #
    error_page   500 502 503 504  /50x.html;
    location = /50x.html {
        root   /usr/share/nginx/html;
    }
    
    listen 443 ssl; # managed by Certbot
    ssl_certificate /etc/letsencrypt/live/factevis.l2-2.ephec-ti.be/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/factevis.l2-2.ephec-ti.be/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot

}

server {
    if ($host = factevis.l2-2.ephec-ti.be) {
        return 301 https://$host$request_uri;
    } # managed by Certbot


    listen       80;
    server_name  factevis.l2-2.ephec-ti.be;
    return 404; # managed by Certbot
}
```
