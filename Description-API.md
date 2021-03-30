# Description de l'API

Sur ce page vous retrouvez la description de notre  API (ressources, endpoints, paramètres, réponses, exemples, idéalement réalisée avec un outil adapté ...).

## RESSOURCES

Pour un programme conçu dans le domaine de construction et rénovation de bâtiments. Les ressources seront : 

* Facturation : création, modification, impression, enregistrement et suppression,
* Devis : création, modification, impression, enregistrement et suppression,
* Articles : ajout, modification, enregistrement et suppression,
* Clients : ajout, modification, enregistrement et suppression,
* Listes d'articles : création, modification, impression, enregistrement et suppression,
* Étiquettes : création, modification, impression, enregistrement et suppression,
* Suivi de matériel emprunté : ajout, modification, suppression et enregistrement.

### Exemple :

Une ressource Clients pourrait comporter comme informations supplémentaires : 

* nom 
* prenom 
* titre 
* societe 
* langue 

Quand notre utilisateur ajoute un client en utilisant l'application Web, cela donne : 

1. Notre API envoie la requête du navigateur (le client) aux serveurs de l’application pour l'ajout d'un client  dans une base de données
2. la requête met à jour la base de données pour qu'il ait un client en plus.

## ENDPOINTS

L’URL de la requête est l’endpoint complet que vous utilisez pour votre requête. Il associe le nom de domaine + le path de votre ressource. À présent, vous savez comment accéder aux données que vous souhaitez ! 

### Facturation 

<table border="1" >
<thead>
<tr>

<th>#</th>

<th>Route</th>

<th>Méthode</th>

<th>Type</th>

<th> Route complet</th>

<th>Description</th>

</tr>
</thead>
<body>

<tr>
<td>1.</td>
<td>/Facture</td>
<td>GET</td>
<td>JSON</td>
<td>http://localhost:5000/api/Facture</td>
<td>Obtenez toutes les données des factures enregistrer</td>
</tr>

<tr>
<td>2.</td>
<td>/Facture/{id}</td>
<td>GET</td>
<td>JSON</td>
<td>http://localhost:5000/api/Facture/{id}</td>
<td>Obtenez  les données d'une facture enregistrer via son ID</td>
</tr>

<tr>
<td>3.</td>
<td>/Facture/ajout</td>
<td>POST</td>
<td>JSON</td>
<td>http://localhost:5000/api/Facture/ajout</td>
<td>Ajoute une facture dans la base de données</td>
</tr>

<tr>
<td>4.</td>
<td>/Facture/modifier/{id}</td>
<td>PUT</td>
<td>JSON</td>
<td>http://localhost:5000/api/Facture/modifier/{id}</td>
<td>Modifier (mettre à jour) une facture via son ID</td>
</tr>

<tr>
<td>5.</td>
<td>/Facture/supprimer/{id}</td>
<td>DELETE</td>
<td>JSON</td>
<td>http://localhost:5000/api/Facture/supprimer/{id}</td>
<td>Supprimer une facture via son ID</td>
</tr>

</body>
</table>


### Devis 

<table border="1" >
<thead>
<tr>

<th>#</th>

<th>Route</th>

<th>Méthode</th>

<th>Type</th>

<th> Route complet</th>

<th>Description</th>

</tr>
</thead>
<body>

<tr>
<td>1.</td>
<td>/Devis</td>
<td>GET</td>
<td>JSON</td>
<td>http://localhost:5000/api/Devis</td>
<td>Obtenez toutes les données des Devis enregistrer</td>
</tr>

<tr>
<td>2.</td>
<td>/Devis/{id}</td>
<td>GET</td>
<td>JSON</td>
<td>http://localhost:5000/api/Devis/{id}</td>
<td>Obtenez  les données d'un Devis enregistrer via son ID</td>
</tr>

<tr>
<td>3.</td>
<td>/Devis/ajout</td>
<td>POST</td>
<td>JSON</td>
<td>http://localhost:5000/api/Devis/ajout</td>
<td>Ajoute un Devis dans la base de données</td>
</tr>

<tr>
<td>4.</td>
<td>/Devis/modifier/{id}</td>
<td>PUT</td>
<td>JSON</td>
<td>http://localhost:5000/api/Devis/modifier/{id}</td>
<td>Modifier (mettre à jour) un Devis via son ID</td>
</tr>

<tr>
<td>5.</td>
<td>/Devis/supprimer/{id}</td>
<td>DELETE</td>
<td>JSON</td>
<td>http://localhost:5000/api/Devis/supprimer/{id}</td>
<td>Supprimer un Devis via son ID</td>
</tr>

</body>
</table>

### Articles 

<table border="1" >
<thead>
<tr>

<th>#</th>

<th>Route</th>

<th>Méthode</th>

<th>Type</th>

<th> Route complet</th>

<th>Description</th>

</tr>
</thead>
<body>

<tr>
<td>1.</td>
<td>/Articles</td>
<td>GET</td>
<td>JSON</td>
<td>http://localhost:5000/api/Articles</td>
<td>Obtenez toutes les données des Articles enregistrer</td>
</tr>

<tr>
<td>2.</td>
<td>/Articles/{id}</td>
<td>GET</td>
<td>JSON</td>
<td>http://localhost:5000/api/Articles/{id}</td>
<td>Obtenez  les données d'un Article enregistrer via son ID</td>
</tr>

<tr>
<td>3.</td>
<td>/Articles/ajout</td>
<td>POST</td>
<td>JSON</td>
<td>http://localhost:5000/api/Articles/ajout</td>
<td>Ajoute un Article dans la base de données</td>
</tr>

<tr>
<td>4.</td>
<td>/Articles/modifier/{id}</td>
<td>PUT</td>
<td>JSON</td>
<td>http://localhost:5000/api/Articles/modifier/{id}</td>
<td>Modifier (mettre à jour) un Article via son ID</td>
</tr>

<tr>
<td>5.</td>
<td>/Articles/supprimer/{id}</td>
<td>DELETE</td>
<td>JSON</td>
<td>http://localhost:5000/api/Articles/supprimer/{id}</td>
<td>Supprimer un Article via son ID</td>
</tr>

</body>
</table>


 

### Clients

<table border="1" >
<thead>
<tr>

<th>#</th>

<th>Route</th>

<th>Méthode</th>

<th>Type</th>

<th> Route complet</th>

<th>Description</th>

</tr>
</thead>
<body>

<tr>
<td>1.</td>
<td>/Clients</td>
<td>GET</td>
<td>JSON</td>
<td>http://localhost:5000/api/Clients</td>
<td>Obtenez toutes les données des Clients enregistrer</td>
</tr>

<tr>
<td>2.</td>
<td>/Clients/{id}</td>
<td>GET</td>
<td>JSON</td>
<td>http://localhost:5000/api/Clients/{id}</td>
<td>Obtenez  les données d'un Client enregistrer via son ID</td>
</tr>

<tr>
<td>3.</td>
<td>/Clients/ajout</td>
<td>POST</td>
<td>JSON</td>
<td>http://localhost:5000/api/Clients/ajout</td>
<td>Ajoute d'un Client dans la base de données</td>
</tr>

<tr>
<td>4.</td>
<td>/Clients/modifier/{id}</td>
<td>PUT</td>
<td>JSON</td>
<td>http://localhost:5000/api/Clients/modifier/{id}</td>
<td>Modifier (mettre à jour) un Client via son ID</td>
</tr>

<tr>
<td>5.</td>
<td>/Clients/supprimer/{id}</td>
<td>DELETE</td>
<td>JSON</td>
<td>http://localhost:5000/api/Clients/supprimer/{id}</td>
<td>Supprimer un Client via son ID</td>
</tr>

</body>
</table>




### Étiquettes

<table border="1" >
<thead>
<tr>

<th>#</th>

<th>Route</th>

<th>Méthode</th>

<th>Type</th>

<th> Route complet</th>

<th>Description</th>

</tr>
</thead>
<body>

<tr>
<td>1.</td>
<td>/Etiquettes</td>
<td>GET</td>
<td>JSON</td>
<td>http://localhost:5000/api/Etiquettes</td>
<td>Obtenez toutes les données des Etiquettes enregistrer</td>
</tr>

<tr>
<td>2.</td>
<td>/Etiquettes/{id}</td>
<td>GET</td>
<td>JSON</td>
<td>http://localhost:5000/api/Etiquettes/{id}</td>
<td>Obtenez  les données d'une Etiquettes enregistrer via son ID</td>
</tr>

<tr>
<td>3.</td>
<td>/Etiquettes/ajout</td>
<td>POST</td>
<td>JSON</td>
<td>http://localhost:5000/api/Etiquettes/ajout</td>
<td>Ajoute d'une Etiquettes dans la base de données</td>
</tr>

<tr>
<td>4.</td>
<td>/Etiquettes/modifier/{id}</td>
<td>PUT</td>
<td>JSON</td>
<td>http://localhost:5000/api/Etiquettes/modifier/{id}</td>
<td>Modifier (mettre à jour) une Etiquettes via son ID</td>
</tr>

<tr>
<td>5.</td>
<td>/Etiquettes/supprimer/{id}</td>
<td>DELETE</td>
<td>JSON</td>
<td>http://localhost:5000/api/Etiquettes/supprimer/{id}</td>
<td>Supprimer une Etiquettes via son ID</td>
</tr>

</body>
</table>

 


### Suivi de matériel emprunté 

<table border="1" >
<thead>
<tr>

<th>#</th>

<th>Route</th>

<th>Méthode</th>

<th>Type</th>

<th> Route complet</th>

<th>Description</th>

</tr>
</thead>
<body>

<tr>
<td>1.</td>
<td>/Suivi </td>
<td>GET</td>
<td>JSON</td>
<td>http://localhost:5000/api/Suivi </td>
<td>Obtenez toutes les données des Suivi  enregistrer</td>
</tr>

<tr>
<td>2.</td>
<td>/Suivi /{id}</td>
<td>GET</td>
<td>JSON</td>
<td>http://localhost:5000/api/Suivi /{id}</td>
<td>Obtenez  les données d'un Suivi  enregistrer via son ID</td>
</tr>

<tr>
<td>3.</td>
<td>/Suivi /ajout</td>
<td>POST</td>
<td>JSON</td>
<td>http://localhost:5000/api/Suivi /ajout</td>
<td>Ajoute d'un Suivi dans la base de données</td>
</tr>

<tr>
<td>4.</td>
<td>/Suivi/modifier/{id}</td>
<td>PUT</td>
<td>JSON</td>
<td>http://localhost:5000/api/Suivi /modifier/{id}</td>
<td>Modifier (mettre à jour) un Suivi via son ID</td>
</tr>

<tr>
<td>5.</td>
<td>/Suivi/supprimer/{id}</td>
<td>DELETE</td>
<td>JSON</td>
<td>http://localhost:5000/api/Suivi/supprimer/{id}</td>
<td>Supprimer un Suivi via son ID</td>
</tr>

</body>
</table>



## Paramètres 

Les paramètres d'une requête JSON pour ajout un client en POST sont : 

* name
* firstName
* societe
* titre
* langue

## Réponse

La réponse ce mon api enregistrement_client est l'envoie des données de mon formulaire vers le serveur FLASK qui enregistreras cela dans une base de données.

### exemple

Pour un monsieur Eric Zemour de la société FranceHaineuse avec la langue FR, qui seras enregistré, la requête JSON que recevra mon serveur flask est **{'name': 'Eric', 'firstName': 'Zemour', 'societe': 'FranceHaineuse', 'titre': 'Mr', 'langue': 'FR'}**

Et me rétorque cela : 
127.0.0.1 - - [23/Mar/2021 19:52:19] "POST /api/enregistrement_client HTTP/1.1" 200 , qu'une requête GET à bien été sollicité.















