# Runbook

Toutes les commandes sont lancées depuis `/opt` (racine du dépôt), sauf mention contraire.

## Vérifier l'état du serveur

```bash
scripts/status.sh
```

Une ligne par app/service : commit du sous-module, conteneurs sains/total, `.env` présent,
route publiée et à jour. Code de sortie non nul dès qu'une ligne est anormale — utilisable en
supervision (cron + alerte sur échec).

## Mettre à jour depuis le dépôt

```bash
scripts/update.sh                 # git pull --ff-only + sous-modules + permissions + routes
scripts/update.sh --deploy        # + redéploie les apps dont le sous-module a changé
```

Refuse si l'arbre git n'est pas propre ou si la branche n'est pas `main` (`--force` pour passer
outre). Jamais de fusion ni de rebase : `git fetch`, puis avance rapide sur `origin/main`.

Chaque déploiement automatique crée dans `/opt` un commit local, jamais poussé
(`chore(apps): <app> suit <commit> (déploiement)`, par `scripts/app-bump.sh`) ;
`scripts/status.sh` affiche leur nombre. Quand `origin/main` a avancé de son côté, `update.sh`
réconcilie seul, à condition que les commits locaux ne déplacent que des pointeurs `apps/*` :

- l'historique local est refait sur `origin/main` (l'ancien HEAD reste dans
  `refs/opt-update/avant-<horodatage>` : `git for-each-ref refs/opt-update`) ;
- pour chaque app déplacée localement, le pointeur garde le plus récent des deux commits, celui
  déployé ou celui d'`origin/main` ; si c'est le déployé, un commit
  `chore(apps): <app> suit <commit> (déploiement)` le réenregistre par-dessus `origin/main`.

Sinon il s'arrête **avant toute modification**, code 4, dans deux cas :

1. **Un commit local touche autre chose qu'un pointeur `apps/*`** (correctif fait à la main sur
   le serveur). Le reporter dans le dépôt depuis un poste, puis réaligner le serveur :

   ```bash
   git log --oneline origin/main..main                  # commits locaux
   git format-patch origin/main..main -o /root/opt-patches   # les garder (git am sur le poste)
   git branch sauvegarde-$(date +%Y%m%d) main           # filet de sécurité
   git reset --keep origin/main
   scripts/update.sh
   ```

2. **Le commit déployé d'une app et celui d'`origin/main` n'ont pas d'historique commun**
   (historique de l'app réécrit, `push --force`). Repartir d'`origin/main`, puis redéployer
   l'app sur le dernier commit de sa branche `main` :

   ```bash
   git branch sauvegarde-$(date +%Y%m%d) main
   git reset --keep origin/main
   scripts/update.sh
   sudo opt-deploy <app>
   ```

`update.sh`, `backup.sh`, `restore.sh`, `app-deploy.sh`, `app-bump.sh`, `routes-sync.sh` (hors
`--check` et `--validate-only`) et `opt-deploy` partagent un verrou (`/run/lock/opt-deploy.lock`) :
une seule opération à la fois, les autres attendent jusqu'à 15 min (« attente du verrou »), puis
abandonnent (code 1). Un script lancé par un autre qui détient le verrou ne l'attend pas. Voir
qui le tient : `fuser -v /run/lock/opt-deploy.lock`.

## Déployer une app

```bash
sudo opt-deploy <nom>             # dernier commit de main : exactement ce que fait la CI
scripts/app-deploy.sh <nom>       # commit actuel, sans git : build/pull, up -d, healthchecks, route
scripts/app-deploy.sh --all       # proxy, puis chaque service, puis chaque app
```

## Déploiements automatiques (CI des apps)

```bash
scripts/deploy-install.sh --status          # règle sudo et clé CI de chaque app
tail -n 50 /var/log/opt-deploy.log          # historique (qui, quoi, quel commit, résultat)
scripts/deploy-install.sh --revoke <nom>    # couper la CI d'une app (clé fuitée, gel…)
```

Pannes fréquentes et remèdes : tableau « Dépannage » de `docs/ci-deploy.md`.

## Consulter les journaux

```bash
docker compose -f proxy/docker-compose.yml logs -f caddy      # proxy
cd apps/<nom> && docker compose logs -f                        # une app
```

## Recharger uniquement les routes (après avoir modifié un Caddyfile à la main)

```bash
scripts/routes-sync.sh            # valide, copie dans proxy/sites/, recharge Caddy
scripts/routes-sync.sh --check    # signale un écart sans rien modifier (utile en CI/cron)
```

Une configuration invalide ne remplace **jamais** `proxy/sites/` : Caddy garde son ancienne
configuration tant que la nouvelle n'est pas validée.

## Sauvegarder / restaurer

```bash
scripts/backup.sh                          # volumes Docker + .env -> /var/backups/vps-opt/opt-<horodatage>.tar.gz
scripts/backup.sh --stop --keep-days 30    # cohérence des bases SQLite (arrête, copie, redémarre)
ls -lt /var/backups/vps-opt/               # archives disponibles, la plus récente en premier
scripts/restore.sh /var/backups/vps-opt/opt-<horodatage>.tar.gz --only uptime-kuma_data
```

Les archives nocturnes (et leur `.sha256`) vont dans `/var/backups/vps-opt/`, hors du dépôt
(`--dest` ou la variable `BACKUP_DIR` pour un autre dossier). Rétention par défaut : 14 jours
(`--keep-days N`, `0` pour ne jamais purger). Ce dossier contient tous les `.env` : mode 700,
contrôlé par `scripts/check.sh` et rétabli par `scripts/fix-perms.sh`.

À ne pas confondre avec le dossier `backups/` du dépôt (ignoré par git, mode 700 lui aussi), qui
ne reçoit que les sauvegardes d'avant migration (`scripts/migrate-traefik-to-caddy.sh`,
`backups/pre-migration-<horodatage>/`) et les `.env` des apps retirées (`scripts/app-remove.sh`, `backups/removed/`).

Ne concerne pas les données métier d'une app dont la base est externe (ex. Supabase pour
`bourse-tracker` : voir `apps/bourse-tracker/infra/backup.sh`, indépendant de celui-ci).

## Contrôler la conformité de l'ensemble

```bash
scripts/check.sh
```

À lancer avant tout commit ou déploiement important. Vérifie : forme des scripts (shebang,
`set -euo pipefail`, LF, bit exécutable), permissions, cohérence des sous-modules, absence de
secret versionné, contrat de chaque app/service (alias en double, ports publiés, `docker.sock`,
nom de projet, cible du `reverse_proxy`), validité de la configuration Caddy assemblée.

## Journal (`apps/journal`)

Un seul compte, créé depuis le navigateur avec une invitation à usage unique (30 min) :

```bash
cd apps/journal && docker compose exec journal node apps/server/src/cli.ts create-invite
```

Les données sont chiffrées de bout en bout : aucune commande serveur ne peut les lire ni les
rouvrir. TOTP perdu (`reset-totp`), mot de passe perdu, sauvegarde et restauration du volume
`journal_data` : `apps/journal/docs/runbook.md`.

## Monter la version d'une image

Chaque image du proxy et des services est figée sur une version complète
(`caddy:2.11.9-alpine`, `louislam/uptime-kuma:2.5.12`, `postgres:17.12`…) : un
`docker compose pull` ne change jamais de version tout seul, et le commit de `/opt` dit
exactement ce qui tourne. Dependabot (`.github/dependabot.yml`) ouvre chaque semaine une pull
request par nouvelle version. Pour monter :

1. Lire les notes de version (migrations, changements cassants), puis fusionner la pull request
   de Dependabot, ou changer l'étiquette à la main dans le `docker-compose.yml` et la pousser.
2. Sur le serveur :

   ```bash
   scripts/update.sh
   scripts/app-deploy.sh <unité>     # proxy, uptime-kuma, rybbit…
   ```

3. Retour arrière : remettre l'ancienne étiquette (revert du commit), puis les deux mêmes
   commandes.

Cas particuliers :

- **Postgres** (`services/rybbit`) : Dependabot ne propose que les mineures (`17.x`). Changer de
  majeure exige un dump/restore.
- **ClickHouse** et les images Rybbit suivent la version de Rybbit (voir « Statistiques de
  visite ») : Dependabot ignore ClickHouse.
- **`alpine`**, image auxiliaire de `scripts/backup.sh` et `scripts/restore.sh` (`HELPER_IMAGE`) :
  Dependabot ne lit pas les scripts. La monter à la main, la même dans les deux scripts.
- Après une montée de Caddy, `scripts/routes-sync.sh` valide les routes avec la nouvelle image
  (celle du compose du proxy).

## Statistiques de visite (Rybbit)

Tableau de bord : <https://analytics.eliott-roussille.fr> (`services/rybbit`). Le DNS de ce
sous-domaine doit pointer vers le VPS avant le premier déploiement (certificat).

Première mise en route :

```bash
cp services/rybbit/.env.example services/rybbit/.env
nano services/rybbit/.env               # BETTER_AUTH_SECRET et les 3 mots de passe : openssl rand -hex 32
scripts/fix-perms.sh
scripts/app-deploy.sh rybbit
```

1. Ouvrir le tableau de bord, créer le compte administrateur.
2. Passer `DISABLE_SIGNUP=true` dans `services/rybbit/.env`, puis `scripts/app-deploy.sh rybbit`
   (sinon n'importe qui peut créer un compte).
3. Ajouter les sites **dans cet ordre** : leurs identifiants sont ceux déjà codés en dur dans le
   `data-site-id` de chaque app — vérifier dans le tableau de bord (réglages du site → code de
   suivi) et corriger l'app si un identifiant diffère.

| ID  | Domaine                      | Où est inséré le script                                  |
| --- | ---------------------------- | -------------------------------------------------------- |
| 1   | `eliott-roussille.fr`        | `apps/portfolio/site/index.html`                         |
| 2   | `docs.eliott-roussille.fr`   | `apps/documentation/site/docusaurus.config.ts` (scripts) |
| 3   | `bourse.eliott-roussille.fr` | `apps/bourse-tracker/apps/web/app/layout.tsx`            |

Monter de version : changer `RYBBIT_VERSION` dans `.env` (les notes de version indiquent les
migrations éventuelles), puis `scripts/app-deploy.sh rybbit`. Les volumes ClickHouse/Postgres ne
sont copiés de façon cohérente que par `scripts/backup.sh --stop` (celui du cron).

## Envoi d'emails (relais SMTP)

`services/smtp-relay` : un Postfix interne que tous les services utilisent comme serveur SMTP
(`smtp-relay:587`), et qui transmet à **Resend** (offre gratuite, ~3 000 emails/mois et
~100/jour : largement assez pour des alertes et des invitations). Le VPS n'envoie donc jamais
directement sur Internet : pas de port 25, pas de réputation d'IP à surveiller. Expéditeur :
`noreply@eliott-roussille.fr`.

Le relais exige un compte par service, refuse tout expéditeur hors du domaine vérifié et ne
parle à Resend qu'en TLS vérifié. Aucun port n'est publié.

### 1. Vérifier le domaine chez Resend (une seule fois)

1. <https://resend.com> → **Domains** → **Add Domain** : `eliott-roussille.fr`, région
   `eu-west-1` (Irlande).
2. Chez le registrar, créer les enregistrements DNS que Resend affiche. Recopier les valeurs
   exactes depuis Resend (la clé DKIM est propre au compte) :

   | Type | Nom                 | Rôle                                                         |
   | ---- | ------------------- | ------------------------------------------------------------ |
   | TXT  | `resend._domainkey` | DKIM : clé publique qui prouve que le mail vient bien de toi |
   | MX   | `send`              | Adresse de retour des rebonds (priorité 10)                  |
   | TXT  | `send`              | SPF du sous-domaine d'envoi (`v=spf1 include:… ~all`)        |

   Ils portent sur `send.` et `resend._domainkey.` : rien ne change pour la racine du domaine
   (site, éventuels MX/SPF existants).

3. Recommandé, à ajouter soi-même : TXT `_dmarc` → `v=DMARC1; p=none; rua=mailto:<ton-adresse>`.
   Une fois que tout part correctement depuis quelques semaines (rapports reçus), durcir en
   `p=quarantine`.
4. **Verify DNS Records**, puis attendre l'état **Verified** (de quelques minutes à quelques
   heures selon le registrar).
5. **API Keys** → **Create API Key** : permission « Sending access », domaine
   `eliott-roussille.fr`. Cette clé sert uniquement au relais : on peut la révoquer sans
   toucher à `bourse-tracker`.

Tant que le domaine n'est pas vérifié, Resend refuse tout envoi depuis `noreply@eliott-roussille.fr`.
`scripts/mail-test.sh` affiche alors la réponse de Resend.

### 2. Mise en route

```bash
cp services/smtp-relay/.env.example services/smtp-relay/.env
nano services/smtp-relay/.env      # RELAYHOST_PASSWORD (clé Resend) et un compte par service :
                                   # SMTPD_SASL_USERS=uptime-kuma@eliott-roussille.fr:<openssl rand -hex 24>
scripts/fix-perms.sh
scripts/app-deploy.sh smtp-relay
scripts/mail-test.sh <ton-adresse>   # « accepté par le fournisseur » = tout fonctionne
```

Vérifier l'arrivée dans la boîte de réception, pas dans les spams, et le résultat
« DKIM : PASS » dans l'en-tête complet (« Afficher l'original » sur Gmail).

### 3. Brancher un service

Le conteneur qui envoie doit être sur le réseau `proxy`. C'est déjà le cas d'un service exposé.
Un worker qui ne serait que sur `default` doit rejoindre `proxy` en plus.

| Réglage      | Valeur                                                                              |
| ------------ | ----------------------------------------------------------------------------------- |
| Hôte         | `smtp-relay`                                                                        |
| Port         | `587`                                                                               |
| Sécurité     | aucune : ni TLS ni STARTTLS (le trajet ne quitte pas le pont Docker de l'hôte)      |
| Identifiant  | le compte du service dans `SMTPD_SASL_USERS`, ex. `uptime-kuma@eliott-roussille.fr` |
| Mot de passe | celui du même compte                                                                |
| Expéditeur   | `noreply@eliott-roussille.fr` (tout autre domaine est refusé)                       |

Ajouter un service : ajouter son compte à `SMTPD_SASL_USERS` (séparés par des virgules), puis
`scripts/app-deploy.sh smtp-relay`. Retirer un compte de la même façon lui coupe l'accès.

**Uptime Kuma** : **Paramètres** → **Notifications** → **Configurer une notification** → type
**Email (SMTP)**. Renseigner les valeurs du tableau, régler la sécurité sur « Aucune », mettre
ton adresse dans « À », puis **Tester**. Cocher « Activé par défaut » pour l'appliquer aux
nouvelles sondes.

`bourse-tracker` appelle l'API Resend directement et n'utilise pas le relais. Une fois le
domaine vérifié, il suffit de passer `EMAIL_FROM=Bourse Tracker <noreply@eliott-roussille.fr>`
dans son `.env` pour qu'il puisse écrire aux personnes invitées. Supabase Auth est hébergé
chez Supabase et ne peut pas joindre le relais : configurer directement `smtp.resend.com` dans
son tableau de bord (voir `apps/bourse-tracker/docs/DEPLOY.md`).

## Pannes fréquentes

### Un email n'arrive pas

1. `scripts/mail-test.sh <ton-adresse>`. Le message d'erreur dit qui a refusé :
   - **refusé par le relais** : compte ou mot de passe faux, expéditeur hors de
     `ALLOWED_SENDER_DOMAINS`, ou domaine destinataire qui ne reçoit pas de mail ;
   - **différé** : le mail attend dans la file du relais, qui réessaie tout seul. La raison
     suit : clé Resend invalide (`535`), domaine non vérifié, quota du jour atteint, Resend
     injoignable ;
   - **refusé par le fournisseur** : rejet définitif par Resend ou par le destinataire.
2. `cd services/smtp-relay && docker compose logs postfix --tail=50`. Chaque envoi indique
   `sasl_username=` (quel service) et `status=`.
3. File d'attente : `docker compose exec postfix postqueue -p`. Après correction (nouvelle
   clé, par exemple), `docker compose exec postfix postqueue -f` relance les envois en attente.
4. Arrivé en spam : vérifier dans l'en-tête que DKIM et SPF sont « PASS » (étape 1 de la mise
   en route).

### Un domaine répond 502 / ne répond plus

1. `scripts/status.sh` — la route est-elle publiée (`ok`) ou `ABSENTE`/`OBSOLÈTE` ?
2. `docker compose -f proxy/docker-compose.yml logs caddy --tail=50`
3. Le conteneur cible est-il sain ? `cd apps/<nom> && docker compose ps`
4. `scripts/routes-sync.sh` (republie/recharge)

### Certificat expiré ou jamais émis

- Le port 80 (défi HTTP) et 443 doivent être joignables depuis Internet : `ufw status`,
  et le DNS du domaine doit déjà pointer vers le VPS.
- `docker compose -f proxy/docker-compose.yml logs caddy | grep -i acme`

### `scripts/*.sh` refuse de s'exécuter (Permission denied)

```bash
scripts/fix-perms.sh
```

### Le réseau `proxy` est absent

```bash
scripts/network-create.sh
```

### Un sous-module est en HEAD détachée ou pointe sur un commit inattendu

```bash
git submodule status                  # repère l'app concernée
scripts/app-bump.sh --to <réf> <nom>   # réaligne explicitement (voir docs/architecture.md)
```

### Un volume sans label compose (avertissement de `backup.sh`)

`backup.sh` signale « volume … sans label compose » pour un volume créé hors de `docker compose`
(`docker volume create`, ou `restore.sh` avant qu'il ne pose les labels). Compose réutilise un tel
volume sans jamais lui ajouter ses labels. Il est sauvegardé quand même, par son nom, mais le
plus sûr est de le recréer avec ses labels, ce que fait `restore.sh` :

```bash
scripts/backup.sh --stop                     # archive fraîche qui le contient
cd services/<unité> && docker compose down && cd /opt   # retire les conteneurs (pas les volumes)
scripts/restore.sh --yes --only <volume> /var/backups/vps-opt/opt-<horodatage>.tar.gz
scripts/app-deploy.sh <unité>
```

`backup.sh` signale aussi un volume déclaré par un compose mais absent : normal pour une unité
jamais démarrée, anormal sinon.

### Espace disque bas

```bash
docker system df
docker image prune -f
find /var/backups/vps-opt -name 'opt-*.tar.gz*' -mtime +30   # vieilles sauvegardes (backup.sh purge déjà au-delà de 14 jours)
du -sh /var/backups/vps-opt backups 2> /dev/null               # sauvegardes nocturnes / de migration et apps retirées
```
