# Sécurité MySQL

## Utilisateur spécifique pour le serveur web

Pour augmenter la sécurité au niveau de la base de données, le serveur web disposera uniquement des droits dont il a besoin. Ces droits seront limités à uniquement la ou les bases de données dont il a besoin ainsi que les action qu'il a besoin de faire.  
  
Pour ce faire, il faut d'abord créer un utilisateur avec MySQL spécifiquement pour le site web

```sql
CREATE USER 'factevis'@'localhost' IDENTIFIED BY '<password>';
GRANT SELECT,INSERT,UPDATE,DELETE ON factevis.* TO 'factevis'@'localhost';
FLUSH PRIVILEGES;
```

## Installation Sécure

Grâce a une commande mysql spécifique, nous avons la possibilité d'augmenter la sécurité du serveur MySQL. Des fonctionalités tels qu'une meilleure gestion d'utilisateurs et un cryptage plus avancés sont possibles après l'utilisation de cette commande.

```bash
mysql_secure_installation
```

## Paramètrage d'Écoute
Pour empêcher que quelqu'un se connecte à la base de données depuis un hôte à distance, le serveur est configuré pour autoriser uniquement la connections du localhost ou de l'adresse ip 127.0.0.1.

```mysql.cnf
bind-address=127.0.0.1
```
