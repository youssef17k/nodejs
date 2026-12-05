# TP 04 — Commandes utilisées et leurs rôles

## Partie 1 — Préparation de l'environnement

| Commande | Rôle |
|---|---|
| *git status* | Vérifier l'état du dépôt Git. |
| *git pull origin main* | Récupérer les dernières modifications de la branche main. |
| *docker --version* | Afficher la version de Docker. |
| *docker info* | Vérifier le fonctionnement du moteur Docker. |
| *npm install* | Installer les dépendances du projet. |
| *npm start* | Démarrer l'application Express. |

## Partie 2 — Tests automatisés

| Commande | Rôle |
|---|---|
| *npm install --save-dev jest supertest* | Installer Jest et Supertest comme dépendances de développement. |
| *mkdir src* | Créer le dossier du code source. |
| *mkdir tests* | Créer le dossier des tests. |
| *mkdir tests/unit* | Créer le dossier des tests unitaires. |
| *mkdir tests/integration* | Créer le dossier des tests d'intégration. |
| *npm run test:unit* | Exécuter les tests unitaires. |
| *npm run test:integration* | Exécuter les tests d'intégration. |
| *npm test* | Exécuter les 7 tests. |
| *git add .* | Préparer les modifications. |
| *git commit -m "test: add unit and integration tests"* | Enregistrer les tests. |
| *git push* | Publier les modifications sur GitHub. |

## Partie 3 — Docker

| Commande | Rôle |
|---|---|
| *docker build -t nodejs:1.0 .* | Construire l'image Docker. |
| *docker images* | Afficher les images Docker locales. |
| *docker run -d -p 3009:3000 --name nodejs-app-test nodejs:1.0* | Démarrer le conteneur sur le port 3009 du PC. |
| *docker ps* | Afficher les conteneurs actifs. |
| *curl.exe http://localhost:3009/* | Tester la route principale. |
| *curl.exe http://localhost:3009/hello/Docker* | Tester la salutation personnalisée. |
| *curl.exe http://localhost:3009/health* | Vérifier la route de santé. |
| *docker logs nodejs-app-test* | Consulter les logs du conteneur. |
| *docker stop nodejs-app-test* | Arrêter le conteneur. |
| *docker rm nodejs-app-test* | Supprimer le conteneur. |
| *git add Dockerfile .dockerignore* | Préparer les fichiers Docker. |
| *git commit -m "docker: add Dockerfile"* | Enregistrer les fichiers Docker. |
| *git push* | Publier les fichiers sur GitHub. |

## Partie 4 — Docker Hub

La variable *DOCKERHUB_USERNAME* et le secret *DOCKERHUB_TOKEN* ont été configurés dans les paramètres GitHub Actions.

Le jeton confidentiel n'est pas enregistré dans le code source.

## Partie 5 — Workflow Tests & Docker

| Commande | Rôle |
|---|---|
| *git add .github/workflows/docker.yml* | Préparer le nouveau workflow. |
| *git commit -m "ci: add tests and docker workflow"* | Enregistrer le workflow. |
| *git push* | Déclencher son exécution. |

## Partie 6 — Tests du pipeline et Pull Request

| Commande | Rôle |
|---|---|
| *docker pull youssef17k/nodejs:latest* | Télécharger l'image publiée sur Docker Hub. |
| *npm test* | Vérifier les tests après chaque modification. |
| *git add src/greet.js* | Préparer la modification de la fonction greet. |
| *git commit -m "test: break greet"* | Enregistrer l'erreur volontaire. |
| *git push* | Déclencher le pipeline en échec. |
| *git commit -m "fix"* | Enregistrer la correction du bug. |
| *git checkout -b feature/hello-message* | Créer la branche de fonctionnalité. |
| *git branch --show-current* | Afficher la branche active. |
| *git add .* | Préparer les fichiers modifiés. |
| *git commit -m "feat: new hello message"* | Enregistrer le nouveau message. |
| *git push -u origin feature/hello-message* | Publier la branche sur GitHub. |
| *git checkout main* | Revenir sur main. |
| *git pull origin main* | Récupérer les modifications après la fusion. |
| *git status* | Vérifier que le dépôt local est synchronisé. |# TP 2 — Commandes utilisées et leurs rôles

## Partie 1 — Préparation de l'environnement

| Commande | Rôle |
|---|---|
| *git status* | Vérifier l'état du dépôt Git. |
| *git pull origin main* | Récupérer les dernières modifications de la branche main. |
| *docker --version* | Afficher la version de Docker. |
| *docker info* | Vérifier le fonctionnement du moteur Docker. |
| *npm install* | Installer les dépendances du projet. |
| *npm start* | Démarrer l'application Express. |

## Partie 2 — Tests automatisés

| Commande | Rôle |
|---|---|
| *npm install --save-dev jest supertest* | Installer Jest et Supertest comme dépendances de développement. |
| *mkdir src* | Créer le dossier du code source. |
| *mkdir tests* | Créer le dossier des tests. |
| *mkdir tests/unit* | Créer le dossier des tests unitaires. |
| *mkdir tests/integration* | Créer le dossier des tests d'intégration. |
| *npm run test:unit* | Exécuter les tests unitaires. |
| *npm run test:integration* | Exécuter les tests d'intégration. |
| *npm test* | Exécuter les 7 tests. |
| *git add .* | Préparer les modifications. |
| *git commit -m "test: add unit and integration tests"* | Enregistrer les tests. |
| *git push* | Publier les modifications sur GitHub. |

## Partie 3 — Docker

| Commande | Rôle |
|---|---|
| *docker build -t nodejs:1.0 .* | Construire l'image Docker. |
| *docker images* | Afficher les images Docker locales. |
| *docker run -d -p 3009:3000 --name nodejs-app-test nodejs:1.0* | Démarrer le conteneur sur le port 3009 du PC. |
| *docker ps* | Afficher les conteneurs actifs. |
| *curl.exe http://localhost:3009/* | Tester la route principale. |
| *curl.exe http://localhost:3009/hello/Docker* | Tester la salutation personnalisée. |
| *curl.exe http://localhost:3009/health* | Vérifier la route de santé. |
| *docker logs nodejs-app-test* | Consulter les logs du conteneur. |
| *docker stop nodejs-app-test* | Arrêter le conteneur. |
| *docker rm nodejs-app-test* | Supprimer le conteneur. |
| *git add Dockerfile .dockerignore* | Préparer les fichiers Docker. |
| *git commit -m "docker: add Dockerfile"* | Enregistrer les fichiers Docker. |
| *git push* | Publier les fichiers sur GitHub. |

## Partie 4 — Docker Hub

La variable *DOCKERHUB_USERNAME* et le secret *DOCKERHUB_TOKEN* ont été configurés dans les paramètres GitHub Actions.

Le jeton confidentiel n'est pas enregistré dans le code source.

## Partie 5 — Workflow Tests & Docker

| Commande | Rôle |
|---|---|
| *git add .github/workflows/docker.yml* | Préparer le nouveau workflow. |
| *git commit -m "ci: add tests and docker workflow"* | Enregistrer le workflow. |
| *git push* | Déclencher son exécution. |

## Partie 6 — Tests du pipeline et Pull Request

| Commande | Rôle |
|---|---|
| *docker pull youssef17k/nodejs:latest* | Télécharger l'image publiée sur Docker Hub. |
| *npm test* | Vérifier les tests après chaque modification. |
| *git add src/greet.js* | Préparer la modification de la fonction greet. |
| *git commit -m "test: break greet"* | Enregistrer l'erreur volontaire. |
| *git push* | Déclencher le pipeline en échec. |
| *git commit -m "fix"* | Enregistrer la correction du bug. |
| *git checkout -b feature/hello-message* | Créer la branche de fonctionnalité. |
| *git branch --show-current* | Afficher la branche active. |
| *git add .* | Préparer les fichiers modifiés. |
| *git commit -m "feat: new hello message"* | Enregistrer le nouveau message. |
| *git push -u origin feature/hello-message* | Publier la branche sur GitHub. |
| *git checkout main* | Revenir sur main. |
| *git pull origin main* | Récupérer les modifications après la fusion. |
| *git status* | Vérifier que le dépôt local est synchronisé. |

## TP05 — Commandes et rôles : Déploiement continu

| Commande | Rôle |
|---|---|
| *git checkout main* | Revenir sur la branche principale. |
| *git pull origin main* | Récupérer les dernières modifications depuis GitHub. |
| *git status* | Vérifier l'état du dépôt local. |
| *git add .github/workflows/docker.yml* | Préparer la modification du workflow. |
| *git commit -m "ci: add deploy job"* | Enregistrer l'ajout du job deploy. |
| *git push* | Déclencher le pipeline GitHub Actions. |
| *curl -fsS -X POST "$RENDER_DEPLOY_HOOK_URL"* | Déclencher un déploiement Render. Le secret est fourni par GitHub Actions et sa valeur ne doit jamais apparaître dans le dépôt. |
| *curl -fsS "$APP_URL/health"* | Vérifier la disponibilité de l'application. |
| *npm test* | Exécuter les tests avant publication. |
| *git add src/greet.js* | Préparer la modification de la fonction greet. |
| *git commit -m "test: break greet"* | Enregistrer l'erreur volontaire. |
| *git commit -m "fix"* | Enregistrer la correction. |
| *git checkout -b feature/hello-render* | Créer une branche pour le nouveau message. |
| *git add src/greet.js tests/unit/greet.test.js tests/integration/app.test.js* | Préparer le code et les tests modifiés. |
| *git commit -m "feat: hello render"* | Enregistrer les modifications de la fonctionnalité. |
| *git push -u origin feature/hello-render* | Publier la nouvelle branche sur GitHub. |
| *git checkout main* | Revenir sur main après la fusion. |
| *git pull origin main* | Synchroniser la branche principale après le merge. |