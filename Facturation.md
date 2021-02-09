# Facturation
Le client devra pouvoir créer une facture manuellement ou bien à partir d'un devis créé au paravant. Une facture est imprimé sur une feuille A4 et est composé de plusieurs parties:
* **Un en-tête**: contient les données de l'entreprise,
* **La partie haute de la page**: Contient les informations (Adresse, N° de TVA, nom, ...) du client, la date de création de la facture et le numéro de facture,
* **Le corps de la page**: Contient une descriptions des travaux effectués par l'entreprise ainsi que le montant à payer hors TVA, la date d'échéance de la facture et la date de la finalisation des travaux effectués,
* **Le bas de la page**: Contient les conditions générales de l'entreprise ainsi que le montant hors TVA, le pourcentage de TVA (0%, 6%, 21%) et le montant total TVA comprise.
* **Pied de page**: contient les informations pour la transaction bancaire.

L'en-tête, le bas de page et le pied de page sont des parties statiques et ne seront donc pas modifiés d'une facture à une autre. Pour les informations du client, l'utilisateur pourra indiquer le numéro unique du client ou rechercher les inforrmations à partir du nom et du prénom du client. Enfin, pour le corps de la page l'utilisateur aura le choix de remplir cette partie à l'aide d'un devis créé au paravant ou bien de remplir les champs manuellement.

Les factures et leurs champs respectives seront enregistrés dans la base de données sous un numéro unique par facture un lien est fait avec l'instance client correspondante dans la table client de la base de données et, dans le cas où un devis est lié à la facture, un lien est fait avec le devis correspondant dans la table des devis dans la base de données.

Après enregistrement, une facture peut être modifié, imprimé et/ou suprimmé à tout instant à l'aide de boutons situés dans l'interface graphique du programme. l'utilisateur aura également la possibilité d'avoir un aperçu avant impression.

### Téléphone
Sur un appareil mobile, le programme aura des fonctions plus limités: l'utilisateur aura encore la possibilité de avoir un apperçu de la facture, d'imprimer la facture et de suprimmer une facture. En revanche, l'utilisateur ne pourra pas créer ou modifier une facture sur un téléphone.

### Prototype de la page
Similaire au prototype pour les devis
[[images/facturation_devis.png]]