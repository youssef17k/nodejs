## TP 04 — CI/CD GitHub Actions : Tests et Docker Hub

### Présentation

Ce deuxième TP complète le premier projet Node.js avec des tests automatisés Jest et Supertest, une image Docker et un workflow GitHub Actions assurant les tests, la construction et la publication de l'image sur Docker Hub.

Le workflow `Tests & Docker` comporte trois jobs :

- `unit-tests` : exécute les tests unitaires avec Jest.
- `integration-tests` : vérifie les routes Express avec Supertest.
- `build-and-push` : construit et publie l'image Docker uniquement après la réussite des deux jobs de tests et lors d'un push.

### Questions de synthèse

**1. Quelle est la différence entre un test unitaire et un test d'intégration ? Donnez un exemple de chaque tiré de ce TP.**

Un test unitaire vérifie une fonction isolée, sans serveur ni réseau. Dans ce TP, on teste la fonction `greet()` pour vérifier qu'elle renvoie `Hello Wassim!` lorsque le paramètre est `Wassim`.

Un test d'intégration vérifie le fonctionnement de plusieurs composants ensemble. Dans ce TP, Supertest vérifie que la route `GET /health` renvoie le code HTTP 200 et la réponse JSON `{"status":"ok"}`.

**2. Pourquoi stocker le jeton Docker Hub dans un secret GitHub plutôt que dans le fichier YAML ?**

Le jeton Docker Hub est une information confidentielle. Le stocker dans un secret GitHub permet d'éviter de l'exposer dans le code source public. GitHub Actions peut utiliser le jeton pendant l'exécution du workflow sans l'écrire directement dans le fichier YAML.

**3. Pourquoi le job build-and-push dépend-il des deux jobs de tests ?**

Le job `build-and-push` utilise `needs: [unit-tests, integration-tests]` pour attendre la réussite des deux catégories de tests.

Si un test échoue, la publication est ignorée. Cela empêche de publier une image Docker contenant une erreur détectée par les tests.

**4. Quel est l'intérêt de tagger l'image avec le SHA du commit en plus de latest ?**

Le tag `latest` permet d'identifier l'image correspondant à la dernière publication.

Le tag SHA identifie précisément le commit Git utilisé pour construire l'image. Il facilite la traçabilité des versions et permet de retrouver une image associée à une version précise du code.