Voici tout les test ayant été réaliser : 

# Test Unitaire

Nous avons effectué des tests unitaires à l'aide de la librairie Pytest consacrée aux tests, les test ont été effectuer sur des fonctions tests, par exemple des tests permettant de vérifier [les filtrages d'étiquettes](https://github.com/miguel-antoons/projet_webdev/blob/main/flask/tests/test_etiquette.py) , Ligne 219-234 .




Exemple : 

- Tester la fonction filter

```python3
 def test2_get_filter1(self):
        response = set_arguments('')
        assert response == ("1999-01-01", "%Y-%m-%d", 1, 999999999, )
```


# Test D'intégration

Pytest API,BDD

# Test End-to-End