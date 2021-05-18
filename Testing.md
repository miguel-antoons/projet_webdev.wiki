Voici tout les test ayant été réaliser : 

# Test Unitaire

Nous avons effectué des tests unitaires à l'aide de la librairie [Pytest](https://docs.pytest.org/en/6.2.x/contents.html) consacrée aux tests, les tests unitaires ont été effectuer sur des fonctions tests, par exemple des tests permettant de vérifier [les filtrages d'étiquettes](https://github.com/miguel-antoons/projet_webdev/blob/main/flask/tests/test_etiquette.py) , Ligne 219-234 .




Exemple : 

- Tester la fonction filter

```python3
 def test2_get_filter1(self):
        response = set_arguments('')
        assert response == ("1999-01-01", "%Y-%m-%d", 1, 999999999, )
```


# Test D'intégration

Nous avons effectué des tests unitaires à l'aide de la librairie [Pytest](https://docs.pytest.org/en/6.2.x/contents.html) consacrée aux tests, les tests d'intégrations ont été effectuer sur la base de données ou les API .

Exemple : 

- Test [l'API de factures](https://github.com/miguel-antoons/projet_webdev/blob/main/flask/tests/test_facture.py)
- Test [Base de données](https://github.com/miguel-antoons/projet_webdev/blob/main/flask/conftest.py) 

# Test End-to-End

Nous avons effectué des tests End-To-End à l'aide de [Selenium](https://www.selenium.dev/documentation/fr/introduction/on_test_automation/)` , nous avons utilisé l'extension WEB [Selenium WebDriver](https://www.selenium.dev/documentation/fr/getting_started_with_webdriver/) qui permet l'automatisation des tests sur un navigateur.

# Tests Automatisés

Avec l'aide de  Github Actions est une solution d’intégration continue et déploiement automatisé (CI/CD). C’est une extension de Github.

Voici l'actions qui a été exécuter : [Action](https://github.com/miguel-antoons/projet_webdev/blob/main/.github/workflows/python_tests.yml)

