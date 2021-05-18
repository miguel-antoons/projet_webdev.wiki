# HTTPS
Pour sécuriser la communication entre le serveur et le client, l'utilisation d'HTTPS est indispensable. Pour ça, il faut que le port écoute uniquement sur le port 443 et non plus sur le port 80. Ensuite, à l'aide de Certbot et d'un certificat venant de "Let's Encypt" il faut générer et renouveler régulièrement le certificat SSL. Dans la configuration de NginX on s'assure qu'on utilise bien le port 443 et on spécifie ou trouver les fichier pour la certification et le chiffrement SSL. Enfin, on spécifie quels version de SSL/TLS utiliser.
<br><br>
**Configuration**  
  

<pre>
--générer le certificat SSL--
certonly --webroot --webroot-path=/var/www/certbot --email your-email@domain.com --agree-tos --no-eff-email -d l2-2.ephec-ti.be -d factevis.l2-2.ephec-ti.be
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

### Interdire l'accès au site pour des non-humains
Pour bloquer les attaques de déni de service distribué, l'accès au site par des entités non humaines sera interdit. Ceci sera fait grâce au fichier de configuration de bind. Ce dernier reverra le code "403 - Forbidden" au client qui (non-humain) qui essaye d'accéder au site.
<pre>
if ($http_user_agent ~* LWP::Simple|BBBike|wget) {
     return 403;
}
</pre>

# Utilisateur spécifique pour le serveur web
Pour augmenter la sécurité au niveau de la base de données, le serveur web disposera uniquement des droits dont il a besoin. Ces droits seront limités à uniquement la ou les bases de données dont il a besoin ainsi que les action qu'il a besoin de faire.  
  
Pour ce faire, il faut d'abord créer un utilisateur avec MySQL spécifiquement pour le site web
<pre>
mysql> CREATE USER 'factevis'@'localhost' IDENTIFIED BY '<password>';
mysql> GRANT SELECT,INSERT,UPDATE ON example_database.* TO 'factevis'@'localhost';
mysql> FLUSH PRIVILEGES;
</pre>


# Tests de la sécurité
Pour tester la sécurité de notre site, nous avons été sur différent site qui permettent de scanner et de trouver les menaces potentiels.
1. https://sitecheck.sucuri.net/  
Permet de vérifier les risques de sécurité sur notre site grâce à différents tests.  
  
[[images/sucuri.PNG]]

2. https://www.ssllabs.com/ssltest/  
Permet de vérifier les certificats , la configuration SSL TSL, ...  
  
![qualys scan](images/qualys.PNG)
  
3. https://webscan.upguard.com/  
Les résultats des tests sont classés dans les groupes suivants:   
* Risques liés au site Web
* Risques liés aux e-mails  
* Sécurité Internet  
* Phishing et logiciels malveillants  
* Protection de la marque  
* Bon pour obtenir une posture de sécurité rapide de votre site Web.
  
![upGuard scan](images/upGuard.PNG)

# Tester l'accessibilité du site  
1. https://validator.w3.org/checklink  
L’outil vérifie la validité des liens sur nos pages et relève ceux qui sont brisés. 
  
![w3 checklink scan](images/w3.PNG)

2. https://ready.mobi/  
Sur une échelle de 0 à 5, mobiReady vous révèle l’adaptabilité de vos pages aux appareils mobiles. Encore mieux, l’outil vous suggère des solutions pour améliorer votre score en cas de mauvaise note.  

![ready-mobi scan](images/ready-mobi.PNG)

# Sources
* https://www.linuxtechi.com/harden-secure-nginx-web-server-linux/
* https://www.howtoforge.com/tips-and-tricks-to-secure-your-nginx-web-server/#prevent-information-disclosure
* https://certbot.eff.org/lets-encrypt/debianbuster-nginx
* https://stackoverflow.com/questions/3354242/a-better-approach-than-storing-mysql-password-in-plain-text-in-config-file
<br><br>
## Sources Importantes pour le HTTPS
* https://pentacent.medium.com/nginx-and-lets-encrypt-with-docker-in-less-than-5-minutes-b4b8a60d3a71
* https://www.cloudbooklet.com/how-to-install-nginx-and-lets-encrypt-with-docker-ubuntu-20-04/  


Utiliser la combination des sources pour générer le certificat ssl et activer HTTPS sur nginX.  

## Pour créer et gérer les permissions de MySQL
* https://www.digitalocean.com/community/tutorials/how-to-create-a-new-user-and-grant-permissions-in-mysql
