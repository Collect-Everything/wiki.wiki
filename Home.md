# Collect&verything wiki

## Lancement de l'application
### Collect&verything Back
1. Récupérer le projet en local
2. Utiliser la commande `yarn install` pour récupérer les dépendances du projet
3. Utiliser la commande `yarn build:packages` pour construire les packages commun
4. Penser à démarrer Docker
5. Si vous utilisez un pc sous Linux ou MacOS utiliser la commande `make start-db`, sinon si vous êtes sur windows utiliser la commande `docker compose --env-file .env -f ./docker/infra-docker-compose.yml up -d --force-recreate --build`
6. Assurez-vous que le conteneur docker de la db tourne et que la db comporte bien des tables
7. Si vous avez un bon pc vous pouvez tenter d'executer la commande `yarn dev --concurrency 19` à la racine