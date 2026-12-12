# Python Pipeline CI/CD

[![CI](https://github.com/azigani/python_pipeline_cicd/actions/workflows/ci-build.yaml/badge.svg?branch=master)](https://github.com/azigani/python_pipeline_cicd/actions/workflows/ci-build.yaml)

## Présentation

Application web de démonstration construite avec Flask. Elle présente des informations système et des métriques de supervision : processeur, mémoire, disques, réseau et processus.

| Route | Description |
| --- | --- |
| `/` | Page d’accueil |
| `/info` | Informations sur le système et le processeur |
| `/monitor` | Tableau de bord de supervision |
| `/api/monitor` | Métriques système au format JSON |
| `/api/process` | Informations sur les processus au format JSON |

Le projet inclut des tests automatisés, des vérifications de style, une image Docker et des workflows GitHub Actions pour la livraison continue sur GitHub Container Registry (GHCR).

## Technologies

- Python 3.12+
- Flask
- psutil et py-cpuinfo
- pytest, Black et Flake8
- Docker et GitHub Actions

## Exécution locale

### Linux, WSL ou macOS

Prérequis : Python 3.12+, GNU Make et Bash.

```bash
git clone https://github.com/azigani/python_pipeline_cicd.git
cd python_pipeline_cicd
make test
make lint
make run
```

L’application écoute sur <http://localhost:5000>. Pour modifier le port, définissez la variable d’environnement `PORT`.

### Windows sans WSL

Depuis l’invite de commandes, créez un environnement virtuel et installez les dépendances :

```cmd
py -3.12 -m venv src\.venv312
src\.venv312\Scripts\python.exe -m pip install -r src\requirements.txt
```

Lancez les tests ou l’application :

```cmd
src\.venv312\Scripts\python.exe -m pytest -v
src\.venv312\Scripts\python.exe src\run.py
```

## Exécution avec Docker

Construisez et démarrez l’image localement :

```bash
docker build -f build/Dockerfile -t python_pipeline_cicd .
docker run --rm -p 5000:5000 python_pipeline_cicd
```

## Pipeline CI/CD

Les workflows se trouvent dans [`.github/workflows/`](.github/workflows/). Le pipeline utilise la branche `master` comme branche principale.

### Intégration continue (CI)

Le workflow `ci-build.yaml` s’exécute à chaque push sur `master` et pour chaque pull request. Il :

1. vérifie le format avec Black et le lint avec Flake8 ;
2. exécute les tests pytest et produit `test-results.xml` ;
3. archive le rapport et publie les résultats dans GitHub Checks ;
4. construit l’image Docker après la réussite des tests.

### Livraison continue (CD)

- Après un push réussi sur `master`, l’image est publiée sur GHCR avec une étiquette horodatée.
- Lorsqu’une **GitHub Release** est publiée, `publish.yaml` construit et publie les étiquettes correspondant à la version et `latest`.

Les images publiées sont :

```text
ghcr.io/azigani/python_pipeline_cicd:<version>
ghcr.io/azigani/python_pipeline_cicd:latest
```

**La livraison s’arrête à GHCR : aucun déploiement automatique vers un serveur ou un service cloud n’est configuré.**

### Configuration GitHub

1. Dans **Settings → Actions → General**, autorisez les workflows GitHub Actions.
2. Gardez `master` comme branche par défaut, ou adaptez les déclencheurs dans `ci-build.yaml` si vous utilisez un autre nom.
3. Les permissions nécessaires sont déclarées dans les workflows : `checks: write` pour publier les résultats de tests et `packages: write` pour publier sur GHCR. L’authentification utilise le `GITHUB_TOKEN` fourni par GitHub ; aucun PAT ni secret applicatif n’est requis pour ces opérations.
4. Après le premier push sur `master`, vérifiez le paquet dans **Packages**. Si vous voulez autoriser les téléchargements publics, réglez sa visibilité sur **Public** dans les paramètres du paquet GHCR.
5. Pour publier une version, créez une GitHub Release avec un tag tel que `v1.0.0`, puis publiez-la. Le workflow `publish.yaml` pousse l’image versionnée et `latest`.
6. Pour protéger la branche, configurez une règle de protection et exigez la réussite des vérifications CI avant fusion.

## Licence

Distribué sous licence MIT. Voir [LICENSE](LICENSE).
