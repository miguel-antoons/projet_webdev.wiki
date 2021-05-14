## Identification et comparaison des solutions disponibles
* Appache : Le logiciel libre Apache HTTP Server est un serveur HTTP créé et maintenu au sein de la fondation Apache, Appache est conçu pour prendre en charge plusieurs modules lui donnant des fonctionnalités en plus: interprétation de langage , serveur proxy, configuration de serveur.
 
* Ngnix : NGINX Open Source ou NGINX est un logiciel libre de serveur Web ainsi qu'un proxy inverse.

## Comparatif 
La plus grande différence entre Apache et nginx repose sur le design architectural. Ils se discernent par leurs moyen de traiter les connexions, des données sur le trafic et de répondre aux différentes conditions des serveurs. Appache propose une a approche basée sur les processus tandis que nginx opte plus sur une approche basée sur les évènements. 
Contrairement à Apache, Nginx est moins gourmand en consommation de mémoire et le fait qu'il travaille en asynchrone permet de traiter plus de requêtes à la seconde, même si Nginx n’a pas de système de configuration comme Apache donc, bien qu’il soit beaucoup plus efficace et rapide, ce dernier est moins modulable.


| Apache | NGINX |
|:-:|:-:|
| support Unix Linux et Windows  | support tous les systèmes UNIX et Windows partiellement |
| Très populaire, beaucoup de documentation | moins populaire, beaucoup de documentation | 
| flexibilité de configuration, prend en charge la personnalisation du serveur Web via des modules | facile à configurer mais pas assez flexible pour prendre en charge les modules dynamiques et le chargement| 
| grande sécurité | une meilleure sécurité avec la base de code plus petite |


## Solution choisie
La solution pour laquelle nous avons optée sera la solution Nginx.
Nginx est réputé pour ses performances et sa faible consommation mémoire. Cela vient de son architecture : au lieu de dédier un processus ou un thread pour traiter chaque requête, il utilise un modèle événementiel. Cela lui permet notamment de tenir un grand nombre de connexions simultanées sans voir sa consommation mémoire s'envoler, des sites populaire comme github, wordpress l'ont choisi pour cette raison.
Il est aussi l'un des serveurs web les plus populaire, qui permet de gérer un site web sécurisé sans trop de problèmes.


source : (https://kinsta.com/fr/blog/nginx-vs-apache/) <br></br> (https://drupal.stackexchange.com/questions/71610/nginx-vs-apache-are-there-any-actual-usage-comparisons-and-statistcs-out-there) <br></br> 
(https://drupal.stackexchange.com/questions/71610/nginx-vs-apache-are-there-any-actual-usage-comparisons-and-statistcs-out-there)(https://serverguy.com/comparison/apache-vs-nginx/)

## configuration 
<pre>
server {
    root   /home/miguel/projet_webdev/react_code/build;
    server_name  factevis.l2-2.ephec-ti.be;

    # on définit où enregistrer les logs de ce site
    error_log  /etc/nginx/error.log;
    access_log  /etc/nginx/access.log;
    
    # On indique où se trouve les fichier index.hml
    location / {
        limit_except GET HEAD PUT POST DELETE { deny all; }
        index index.html index.htm;
        try_files $uri /index.html;
    }

    # Pour bloquer les agents utilisateurs automatique 
    if ($http_user_agent ~* LWP::Simple|BBBike|wget) {
            return 403;
    }

    # permet de diriger toutes les requêtes commençant par api vers le serveur Gunicorn 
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
    
    # certificat pour le hhtps
    listen 443 ssl; # managed by Certbot
    ssl_certificate /etc/letsencrypt/live/factevis.l2-2.ephec-ti.be/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/factevis.l2-2.ephec-ti.be/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot

}

# permet de rediriger les requêtes du port 80 vers le port 443
server {
    if ($host = factevis.l2-2.ephec-ti.be) {
        return 301 https://$host$request_uri;
    } # managed by Certbot


    listen       80;
    server_name  factevis.l2-2.ephec-ti.be;
    return 404; # managed by Certbot
}

</pre>