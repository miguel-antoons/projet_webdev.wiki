# Description de l'API

Sur cette page vous retrouvez la description de notre  API (ressources, endpoints, paramètres, réponses, exemples, idéalement réalisée avec un outil adapté ...).

## Ressources

Pour un programme conçu dans le domaine de la construction et la rénovation de bâtiments. Les ressources seront : 

* Facturation : création, modification, impression, enregistrement et suppression,
* Devis : création, modification, impression, enregistrement et suppression,
* Articles : ajout, modification, enregistrement et suppression,
* Clients : ajout, modification, enregistrement et suppression,
* Étiquettes : création, modification, impression, enregistrement et suppression,
* Suivi de matériel emprunté : ajout, modification, suppression et enregistrement.

### Exemple :

Une ressource Client pourrait comporter comme informations supplémentaires : 

* nom 
* prenom 
* titre 
* societe 
* langue 

Quand notre utilisateur ajoute un client en utilisant l'application Web, on passe par 2 étapes : 

1. Notre API envoie la requête du navigateur (le client) aux serveurs de l’application pour l'ajout d'un client  dans une base de données
2. la requête met à jour la base de données pour qu'il ait un client en plus.

## Endpoints

L’URL de la requête est l’endpoint complet que vous utilisez pour votre requête. Il associe le nom de domaine et le path de votre ressource. À présent, vous savez comment accéder aux données que vous souhaitez ! 

### Facturation 

<table border="1" >
<thead>
<tr>

<th>#</th>

<th>Route</th>

<th>Méthode</th>

<th>Type</th>

<th> Route complet</th>

<td>Code retour</th>

<th>Description</th>

</tr>
</thead>
<body>

<tr>
<td>1.</td>
<td>/facture</td>
<td>GET</td>
<td>JSON</td>
<td>http://localhost:5000/api/factures</td>
<td>200 OK</td>
<td>Obtenez toutes les données des factures enregistré</td>
</tr>

<tr>
<td>2.</td>
<td>/facture/{id}</td>
<td>GET</td>
<td>JSON</td>
<td>http://localhost:5000/api/facture/{id}</td>
<td>200 OK</td>
<td>Obtenez  les données d'une facture enregistrée via son ID</td>
</tr>

<tr>
<td>3.</td>
<td>/facture/ajout</td>
<td>POST</td>
<td>JSON</td>
<td>http://localhost:5000/api/facture/ajout</td>
<td>201 CREATED</td>
<td>Ajoutez une facture dans la base de données</td>
</tr>

<tr>
<td>4.</td>
<td>/facture/modifier/{id}</td>
<td>PUT</td>
<td>JSON</td>
<td>http://localhost:5000/api/Facture/modifier/{id}</td>
<td>200 OK</td>
<td>Modifier (mettre à jour) une facture via son ID</td>
</tr>

<tr>
<td>5.</td>
<td>/facture/supprimer/{id}</td>
<td>DELETE</td>
<td>JSON</td>
<td>http://localhost:5000/api/facture/supprimer/{id}</td>
<td>200 OK</td>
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

<th> ode de Retour </th>

<th>Description</th>

</tr>
</thead>
<body>

<tr>
<td>1.</td>
<td>/devis</td>
<td>GET</td>
<td>JSON</td>
<td>http://localhost:5000/api/devis</td>
<td>200 OK</td>
<td>Obtenez toutes les données des Devis enregistrés</td>
</tr>

<tr>
<td>2.</td>
<td>/devis/{id}</td>
<td>GET</td>
<td>JSON</td>
<td>http://localhost:5000/api/devis/{id}</td>
<td>200 OK</td>
<td>Obtenez  les données d'un Devis enregistré via son ID</td>
</tr>

<tr>
<td>3.</td>
<td>/devis/ajout</td>
<td>POST</td>
<td>JSON</td>
<td>http://localhost:5000/api/devis/ajout</td>
<td>201 CREATED</td>
<td>Ajoute un Devis dans la base de données</td>
</tr>

<tr>
<td>4.</td>
<td>/devis/modifier/{id}</td>
<td>PUT</td>
<td>JSON</td>
<td>http://localhost:5000/api/devis/modifier/{id}</td>
<td>200 OK</td>
<td>Modifier (mettre à jour) un Devis via son ID</td>
</tr>

<tr>
<td>5.</td>
<td>/devis/supprimer/{id}</td>
<td>DELETE</td>
<td>JSON</td>
<td>http://localhost:5000/api/devis/supprimer/{id}</td>
<td>200 OK</td>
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

<th> Code de Retour </th>

<th>Description</th>

</tr>
</thead>
<body>

<tr>
<td>1.</td>
<td>/article</td>
<td>GET</td>
<td>JSON</td>
<td>http://localhost:5000/api/article</td>
<td>200 OK</td>
<td>Obtenez toutes les données des Articles enregistrés</td>
</tr>

<tr>
<td>2.</td>
<td>/article/{id}</td>
<td>GET</td>
<td>JSON</td>
<td>http://localhost:5000/api/article/{id}</td>
<td>200 OK</td>
<td>Obtenez  les données d'un article enregistré via son ID</td>
</tr>

<tr>
<td>3.</td>
<td>/article/ajout</td>
<td>POST</td>
<td>JSON</td>
<td>http://localhost:5000/api/article/ajout</td>
<td>201 CREATED</td>
<td>Ajoute un article dans la base de données</td>
</tr>

<tr>
<td>4.</td>
<td>/article/modifier/{id}</td>
<td>PUT</td>
<td>JSON</td>
<td>http://localhost:5000/api/article/modifier/{id}</td>
<td>200 OK</td>
<td>Modifier (mettre à jour) un article via son ID</td>
</tr>

<tr>
<td>5.</td>
<td>/article/supprimer/{id}</td>
<td>DELETE</td>
<td>JSON</td>
<td>http://localhost:5000/api/article/supprimer/{id}</td>
<td>200 OK</td>
<td>Supprimer un article via son ID</td>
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

<th>Code de Retour</th>

<th>Description</th>

</tr>
</thead>
<body>

<tr>
<td>1.</td>
<td>/client</td>
<td>GET</td>
<td>JSON</td>
<td>http://localhost:5000/api/client</td>
<td>200 OK</td>
<td>Obtenez toutes les données des clients enregistrés</td>
</tr>

<tr>
<td>2.</td>
<td>/client/{id}</td>
<td>GET</td>
<td>JSON</td>
<td>http://localhost:5000/api/client/{id}</td>
<td>200 OK</td>
<td>Obtenez  les données d'un client enregistré via son ID</td>
</tr>

<tr>
<td>3.</td>
<td>/client/ajout</td>
<td>POST</td>
<td>JSON</td>
<td>http://localhost:5000/api/client/ajout</td>
<td>201 CREATED</td>
<td>Ajout d'un client dans la base de données</td>
</tr>

<tr>
<td>4.</td>
<td>/client/modifier/{id}</td>
<td>PUT</td>
<td>JSON</td>
<td>http://localhost:5000/api/client/modifier/{id}</td>
<td>200 OK</td>
<td>Modifier (mettre à jour) un client via son ID</td>
</tr>

<tr>
<td>5.</td>
<td>/client/supprimer/{id}</td>
<td>DELETE</td>
<td>JSON</td>
<td>http://localhost:5000/api/client/supprimer/{id}</td>
<td>200 OK</td>
<td>Supprimer un client via son ID</td>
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

<th> Route complete</th>

<th>Code de Retour</th>

<th>Description</th>

</tr>
</thead>
<body>

<tr>
<td>1.</td>
<td>/etiquette</td>
<td>GET</td>
<td>JSON</td>
<td>http://localhost:5000/api/etiquette</td>
<td>200 OK</td>
<td>Obtenez toutes les données des étiquettes enregistrées</td>
</tr>

<tr>
<td>2.</td>
<td>/etiquette/{id}</td>
<td>GET</td>
<td>JSON</td>
<td>http://localhost:5000/api/etiquette/{id}</td>
<td>Obtenez  les données d'une étiquette enregistrée via son ID</td>
</tr>

<tr>
<td>3.</td>
<td>/étiquette/ajout</td>
<td>POST</td>
<td>JSON</td>
<td>http://localhost:5000/api/etiquette/ajout</td>
<td>201 CREATED</td>
<td>Ajoute d'une étiquette dans la base de données</td>
</tr>

<tr>
<td>4.</td>
<td>/etiquette/modifier/{id}</td>
<td>PUT</td>
<td>JSON</td>
<td>http://localhost:5000/api/etiquette/modifier/{id}</td>
<td>200 OK</td>
<td>Modifier (mettre à jour) une etiquette via son ID</td>
</tr>

<tr>
<td>5.</td>
<td>/etiquette/supprimer/{id}</td>
<td>DELETE</td>
<td>JSON</td>
<td>http://localhost:5000/api/etiquette/supprimer/{id}</td>
<td>200 OK</td>
<td>Supprimer une étiquette via son ID</td>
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

<th>Code de Retour</th>

<th>Description</th>

</tr>
</thead>
<body>

<tr>
<td>1.</td>
<td>/Suivi </td>
<td>GET</td>
<td>JSON</td>
<td>http://localhost:5000/api/suivi</td>
<td>200 OK</td>
<td>Obtenez toutes les données des Suivis  enregistrés</td>
</tr>

<tr>
<td>2.</td>
<td>/Suivi/{id}</td>
<td>GET</td>
<td>JSON</td>
<td>http://localhost:5000/api/Suivi/{id}</td>
<td>200 OK</td>
<td>Obtenez  les données d'un Suivi enregistré via son ID</td>
</tr>

<tr>
<td>3.</td>
<td>/suivi/ajout</td>
<td>POST</td>
<td>JSON</td>
<td>http://localhost:5000/api/suivi/ajout</td>
<td>201 CREATED</td>
<td>Ajout d'un Suivi dans la base de données</td>
</tr>

<tr>
<td>4.</td>
<td>/suivi/modifier/{id}</td>
<td>PUT</td>
<td>JSON</td>
<td>http://localhost:5000/api/suivi/modifier/{id}</td>
<td>200 OK</td>
<td>Modifier (mettre à jour) un suivi via son ID</td>
</tr>

<tr>
<td>5.</td>
<td>/suivi/supprimer/{id}</td>
<td>DELETE</td>
<td>JSON</td>
<td>http://localhost:5000/api/suivi/supprimer/{id}</td>
<td>200 OK</td>
<td>Supprimer un suivi via son ID</td>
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

La réponse ce mon api /api/Clients/ajout est l'envoie des données de mon formulaire vers le serveur FLASK qui enregistreras cela dans une base de données.

### Exemple

Pour un monsieur Eric Zemour de la société FranceHaineuse avec la langue FR, qui seras enregistré, la requête JSON que recevra mon serveur flask est 

**{'name': 'Eric', 'firstName': 'Zemour', 'societe': 'FranceHaineuse', 'titre': 'Mr', 'langue': 'FR'}**

Et me rétorque cela : 
127.0.0.1 - - [23/Mar/2021 19:52:19] "POST /api/Clients/ajout HTTP/1.1" 200 , qu'une requête POST à bien été sollicité.
