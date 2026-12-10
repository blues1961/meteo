# meteo

Application Node/Express de météo, exécutée avec Docker Compose. Ce README est
l'index opérationnel du dépôt : fonctionnement local, commandes de maintenance
et contrat d'intégration avec `dashboard`.

## Repères techniques

- [`INVARIANTS.md`](INVARIANTS.md) : conventions communes et fichiers requis ;
- [`Makefile`](Makefile) : interface des commandes d'exploitation ;
- [`scripts/`](scripts/) : implémentation des commandes `make` ;
- [`app/weather.js`](app/weather.js) : serveur Express et endpoint Dashboard.

## Démarrage standard

Depuis la racine du projet :

```bash
make dev
make init
make ps
make logs
```

`make init` génère les fichiers d'environnement, vérifie les invariants et
démarre les services manquants. `make up` n'est donc nécessaire ensuite que
pour redémarrer des services arrêtés. `make logs` suit les logs et reste au
premier plan ; `make logs SERVICE=web` limite l'affichage au service `web`.

Pour la production :

```bash
make prod
make init
make ps
```

Séquence de mise à jour standard :

```bash
make prod
make update
```

`make update` sauvegarde d'abord (no-op dans ce dépôt), exécute
`git pull --ff-only`, vérifie les invariants, reconstruit et démarre les
services, puis exécute la migration (no-op) et affiche leur état. Cette commande
modifie donc la copie de travail et l'état des services ; elle n'est pas une
simple vérification.

### Règles

- `.env` doit être un lien symbolique vers `.env.dev` ou `.env.prod`
- `.env.local` contient les secrets et ne doit jamais être commité
- `make check` exige les fichiers d'environnement, charge `.env` et vérifie la
  configuration attendue sans démarrer de service
- `make migrate` est un no-op pour cette application Node/Express
- `make backup` est un no-op car le projet ne gère pas de base locale
- `make restore` n'est pas supporté et termine en erreur

## Conteneurisation

### Developpement (local)

```bash
make dev
make up
make ps
make logs
```

Application: `http://localhost:3003` (ou la valeur `DEV_WEB_PORT` dans `.env.dev`).

### Production (Linode + Traefik)

```bash
make prod
make up
make ps
make logs
```

Mode attendu:
- `.env` est un lien symbolique vers `.env.dev` en developpement.
- `.env` est un lien symbolique vers `.env.prod` sur Linode.
- les secrets sont dans `.env.local` (non commite).

## Gestion des secrets (.env.local)

Le fichier `.env.local` reste local et ne doit pas etre commit.

### 1. Initialiser l'identité du projet

```bash
sed -n '1,40p' .env.template
make dev
make init
```

### 2. Recuperer les secrets depuis mdp.mon-site.ca

```bash
SECRETS_ACCESS_TOKEN="ton_token" npm --prefix app run secrets:pull -- --app meteo --env dev
```

Si ton API retourne un payload chiffre (ex: `ciphertext`/`iv`/`tag`), ajoute:

```bash
SECRETS_ENCRYPTION_KEY="ta_cle_locale" npm --prefix app run secrets:pull -- --app meteo --env dev
```

### Variables supportees par pull-secrets

- `SECRETS_URL` (URL complete de l'API, prioritaire)
- `SECRETS_BASE_URL` (defaut: `https://mdp.mon-site.ca`)
- `SECRETS_ENDPOINT` (defaut: `/api/secrets`)
- `SECRETS_ACCESS_TOKEN` (Bearer token)
- `SECRETS_ENCRYPTION_KEY` (si payload chiffre)
- `SECRETS_OUTPUT_FILE` (defaut: `.env.local`)
- `SECRETS_TEMPLATE_FILE` (defaut: `.env.example`)
- `SECRETS_APP` (defaut: `meteo`)
- `SECRETS_ENV` (defaut: `dev`)

Tu peux aussi utiliser le wrapper:

```bash
./scripts/pull-secrets.sh --app meteo --env dev
```

### Format API attendu

Le script accepte ces formats JSON:

1. Clair:

```json
{ "secrets": { "API_KEY": "xxx", "API_CITY": "montreal,ca" } }
```

2. Chiffre:

```json
{ "ciphertext": "...", "iv": "...", "tag": "...", "salt": "..." }
```

Dans tous les cas, le script:

- verifie les cles attendues de `.env.example`
- ecrit `.env.local` en mode restreint (`600`)
- n'affiche pas les valeurs secretes

Le token local `METEO_API_TOKEN` est généré automatiquement si nécessaire par :

```bash
./scripts/generate-secrets.sh
```

## Integration Dashboard

L'application `meteo` peut servir de source JSON pour `dashboard`.

Variables a definir dans `.env.local` :

```env
API_KEY=
METEO_API_TOKEN=
OPENWEATHER_API_TOKEN=
```

Regles :

- `API_KEY` est la cle fournisseur OpenWeather et reste uniquement cote `meteo` ;
- `METEO_API_TOKEN` est le nom canonique du token inter-apps utilise pour authentifier les appels backend du `dashboard` via l'en-tete `X-Internal-Api-Token` ;
- `OPENWEATHER_API_TOKEN` reste accepte temporairement comme alias de transition ;
- le `dashboard` ne doit jamais stocker `API_KEY`.

Endpoint expose pour le dashboard :

```text
GET /api/dashboard/weather/
```

Parametres optionnels :

- `q`
- `lat`
- `lon`
- `units`
- `lang`

L'appel doit fournir le token inter-apps dans l'en-tête
`X-Internal-Api-Token`. Le serveur répond avec une erreur si le token serveur
est absent ou si le token fourni ne correspond pas.

## Vérification et tests

La vérification d'exploitation disponible est :

```bash
make check
```

Elle contrôle les invariants de fichiers, de lien d'environnement et de
variables nécessaires. Il n'existe actuellement aucun test automatisé
applicatif : la commande `npm test` déclarée dans `app/package.json` échoue
volontairement avec le message indiquant qu'aucun test n'est spécifié. Cette
lacune doit être prise en compte avant de considérer une modification du contrat
Dashboard comme couverte par des tests.
