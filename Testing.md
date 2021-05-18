Voici tout les test ayant été réaliser : 

# Test Unitaire

Nous avons effectué des tests unitaires à l'aide de la librairie Pytest consacrée aux tests, les test ont été effectuer sur des fonctions tests, par exemple des tests permettant de vérifier [les filtrages d'étiquettes](https://github.com/miguel-antoons/projet_webdev/blob/main/flask/tests/test_etiquette.py)


Exemple : 

- Tester la fonction filter

` def test2_get_filter1(self):`
        `response = set_arguments('')`

        `assert response == ("1999-01-01", "%Y-%m-%d", 1, 999999999, )`


`def test2_get_filter2(self):`
        `response = set_arguments('2020')`

        `assert response == ("1999-01-01", "%Y-%m-%d", '2020', '2020', )`



# Test D'intégration

Pytest API,BDD

# Test End-to-End