# User story 3 : description détaillée.

En tant qu'utilisateur du programme, j'aimerais pouvoir enregistrer des clients dans le but de pouvoir les lier à une facture ou un devis. Les champs à compléter pour un client sont : 

* nom (Obligatoire),
*  prénom (Obligatoire), 
* Titre (Mme., Mr., ...) : obligatoire (Mr. par défaut),
* société (Obligatoire), 
* adresse (optionnel), 
* n° de TVA (optionnel), 
* langue (FR ou NL) obligatoire (FR par défaut),
* nom de l'architecte(optionnel),
* téléphone(optionnel), 
* e-mail(optionnel), 
* un commentaire(optionnel).

1. Enregistrement de clients : 

Lors de la création d'un client, vous aurez un formulaire qui vous permettras d'entrer l'ensemble des données du client vers la base de données sur le serveur. Une base de données seras créé pour pouvoir accueillir les clients seras décomposée en plusieurs tables : une table avec les données générale, ensuite une table qui servira de langues, une de pays ... . Un bouton save permettras envoyer les données vers la base de données.

2. Visualisation des clients enregistrer 

Sur la page du formulaire de création de clients , vous aurez sur le côté un tableau permettant de voir tous les clients déjà enregistrer sur votre base de données ainsi que leurs informations précise telle que le nom , prénom , adresse .

