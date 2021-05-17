# HTTPS
Pour sécuriser la communication entre le serveur et le client, l'utilisation d'HTTPS est indispensable. Pour ça, il faut que le port écooute uniquement sur le port 443 et non plus sur le port 80. Ensuite, à l'aide de certbot et d'un certificat venant de "Let's Encypt" il fuat générer et renouvler régulièrement le certificat SSL. Dans la configuration de NginX on s'assure qu'on utilise bien le port 443 et on spécifie ou trouver les fichier pour la certification et le chiffrement SSL. Enfin, on spécifie quels version de SSL/TLS utiliser.
<br><br>
**Configuration**  
  

<pre>
--générer le certificat SSL--
certonly --webroot --webroot-path=/var/www/certbot --email your-email@domain.com --agree-tos --no-eff-email -d l2-2.ephec-ti.be -d b2b.l2-2.ephec-ti.be -d www.l2-2.ephec-ti.be
--renouvler le certificat--
while :; do certbot renew; sleep 12h & wait $${!}; done;'
</pre>
Ensuite, dans le fichier de configuration NginX
<pre>
listen       443 ssl http2;

ssl_protocols TLSv1.2  TLSv1.3 ;
ssl_certificate /etc/nginx/ssl/live/l2-2.ephec-ti.be/fullchain.pem;
ssl_certificate_key /etc/nginx/ssl/live/l2-2.ephec-ti.be/privkey.pem;
</pre>