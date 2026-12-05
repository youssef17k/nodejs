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


## TP05 — CI/CD GitHub Actions : Déploiement continu

### Présentation

Ce TP consiste à automatiser le déploiement d'une application Node.js conteneurisée sur Render à l'aide de GitHub Actions.

Le pipeline comporte quatre jobs :

- `unit-tests` : exécute les tests unitaires.
- `integration-tests` : exécute les tests d'intégration.
- `build-and-push` : construit et publie l'image Docker sur Docker Hub.
- `deploy` : déclenche le déploiement sur Render et effectue un smoke test.

**Application déployée :** https://youssef17k-nodejs.onrender.com

### Questions de synthèse

**1. Quelle est la différence entre livraison continue et déploiement continu ?**

La livraison continue (Continuous Delivery) automatise les vérifications et prépare une application prête à être déployée, mais le passage en production nécessite généralement une validation manuelle.

Le déploiement continu (Continuous Deployment) automatise également la mise en production : chaque modification qui réussit toutes les étapes du pipeline est déployée sans intervention manuelle.

**2. À quoi sert le smoke test ? Que se passe-t-il s'il échoue ?**

Le smoke test vérifie rapidement que l'application déployée est accessible et fonctionne après sa mise en ligne.

Dans ce TP, il envoie une requête HTTP à la route `/health` et attend une réponse HTTP réussie.

Si aucune tentative ne réussit, le job `deploy` échoue et GitHub Actions signale un problème de déploiement. Cela ne signifie pas automatiquement que Render annule la version déjà déployée.

**3. Pourquoi deploy dépend-il de build-and-push et ignore-t-il les Pull Requests ?**

Le job `deploy` utilise `needs: [build-and-push]` pour attendre la réussite de la construction et de la publication de l'image Docker.

Il ignore les Pull Requests grâce à la condition `if`, car les modifications proposées doivent être testées avant leur fusion. Le déploiement en production ne se déclenche qu'après un push sur la branche `main`.

**4. Pour Render : comment récupère-t-il la nouvelle version, comment GitHub Actions s'authentifie-t-il et quelle est la limite de l'offre gratuite ?**

Render récupère l'image `youssef17k/nodejs:latest` depuis Docker Hub lorsqu'un déploiement est déclenché.

GitHub Actions utilise un Deploy Hook Render, enregistré dans le secret `RENDER_DEPLOY_HOOK_URL` de l'environnement `production`, pour demander le déploiement.

L'offre gratuite de Render met le service en veille après environ 15 minutes sans trafic. Son redémarrage peut entraîner un délai lors de la première requête.


