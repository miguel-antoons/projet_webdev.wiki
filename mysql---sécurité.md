# Sécurité MySQL

## Utilisateur spécifique pour le serveur web
Pour augmenter la sécurité au niveau de la base de données, le serveur web disposera uniquement des droits dont il a besoin. Ces droits seront limités à uniquement la ou les bases de données dont il a besoin ainsi que les action qu'il a besoin de faire.  
  
Pour ce faire, il faut d'abord créer un utilisateur avec MySQL spécifiquement pour le site web

```sql
CREATE USER 'factevis'@'localhost' IDENTIFIED BY '<password>';
GRANT SELECT,INSERT,UPDATE,DELETE ON factevis.* TO 'factevis'@'localhost';
FLUSH PRIVILEGES;
```