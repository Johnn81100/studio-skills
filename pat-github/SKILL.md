---
name: pat-github
description: Régénérer, ou révoquer et recréer, le token GitHub fine-grained (PAT) utilisé par le plugin MCP github, avec les 8 permissions validées et le stockage en variable d'environnement. À utiliser quand le token expire (90 jours), quand les outils mcp__plugin_github_github__* renvoient 401/403, ou quand le token a pu fuiter.
---

# Renouvellement du PAT GitHub

## Contexte technique

Le plugin `github@claude-plugins-official` lit son `.mcp.json` :

```json
{ "github": { "type": "http", "url": "https://api.githubcopilot.com/mcp/",
  "headers": { "Authorization": "Bearer ${GITHUB_PERSONAL_ACCESS_TOKEN}" } } }
```

Il n'existe **aucune option OAuth** pour ce plugin (contrairement à Figma). Il
lui faut obligatoirement la variable d'environnement `GITHUB_PERSONAL_ACCESS_TOKEN`.
Ce qu'on choisit, c'est d'où elle vient.

## Étape 0 : diagnostiquer avant de toucher au token

Lire d'abord la note d'échéance (voir étape 5) : un 401 vient le plus souvent
d'un token expiré.

Vérifier ensuite que Claude Code voit la même valeur que la variable
utilisateur. Le test compare les deux sans jamais afficher le token :

```powershell
[Environment]::GetEnvironmentVariable('GITHUB_PERSONAL_ACCESS_TOKEN','User') -ceq $env:GITHUB_PERSONAL_ACCESS_TOKEN
```

`False` signifie que Claude Code n'a pas été relancé depuis la pose de la
variable : aller directement à l'étape 4, le token n'est pas en cause.

Choisir ensuite le chemin :

- **Token expiré, configuration correcte** : régénérer (étape 1, premier cas).
  Permissions et dépôts sont conservés, rien à recocher.
- **Fuite possible, ou configuration à refaire** : révoquer puis recréer
  (étape 1, second cas, puis étape 2).

## Étape 1 : régénérer, ou révoquer l'ancien token

### Cas courant : régénérer

Sur https://github.com/settings/personal-access-tokens, ouvrir le token puis
**Regenerate token**, et choisir **90 jours**. L'ancienne valeur cesse de
fonctionner, permissions et dépôts restent ceux d'avant. Contrôler au passage
la page du token avec le tableau de l'étape 2 et le critère de sélection des
dépôts, puis passer à l'étape 3.

GitHub affiche la nouvelle valeur une seule fois. L'agent ne lit pas la page à
ce moment-là, sinon le token entre dans le transcript.

### Fuite ou configuration à refaire : révoquer puis recréer

Faire révoquer d'abord, nettoyer ensuite : jamais de fenêtre où un token vivant
traîne dans un fichier.

Envoyer l'utilisateur sur https://github.com/settings/tokens, onglet
**Fine-grained tokens**, et supprimer l'ancien.

Si le token était en clair dans un fichier ou a pu être lu par un agent (donc
présent dans un transcript sous `~/.claude/projects/`), insister : le déplacer
ne répare rien, il faut le révoquer.

## Étape 2 — Créer le nouveau

Seulement après une révocation. Après une régénération, ces réglages servent de
référence pour contrôler le token existant.

Réglages validés, à reproduire à l'identique :

- **Repository access : Only select repositories**, jamais « All
  repositories ». C'est l'axe le plus efficace, souvent négligé. Ne cocher que
  les dépôts où le plugin sert vraiment : PR, issues, lecture de la CI.
  `git push` passe par le gestionnaire d'identifiants de Git, pas par ce token :
  un dépôt commité en direct sur sa branche principale, sans PR ni CI, n'a rien
  à y faire. Le token donne l'écriture sur le code et les workflows, donc
  chaque dépôt inutile élargit ce qu'une fuite permet.
- **Expiration : 90 jours** — jamais « No expiration ».

| Repository permission | Niveau |
|---|---|
| Contents | Read and write |
| Issues | Read and write |
| Pull requests | Read and write |
| Workflows | Read and write *(uniquement si push dans `.github/workflows/`)* |
| Metadata | Read *(coché automatiquement)* |
| Actions | Read |
| Commit statuses | Read |
| Secret scanning alerts | Read |

**Account permissions : aucune.**
**Organization permissions :** `Members: Read` uniquement si dépôts d'orga.

### Ce qui reste décoché, et pourquoi

- **Administration** — seule permission couvrant `DELETE /repos` (destruction),
  le `PATCH` de visibilité (privé -> public en un appel), la suppression des
  protections de branche, et l'ajout de collaborateurs. Ce dernier point est le
  plus grave : c'est un accès qui **survit à la révocation du token**. Elle ne
  débloque que `create_repository` et `delete_repository` — créer un dépôt via
  l'interface web à la place. Note : `list_repository_collaborators` relève de
  Metadata, pas d'Administration.
- **Account permissions** — elles ne sont **pas** limitées par le scoping par
  dépôt. `Watching`/`Starring` en Read exposent les noms de dépôts privés hors
  sélection ; `Email addresses` expose les adresses privées. Aucun outil du
  plugin n'en a besoin (`get_me` fonctionne, champ `email` vide).
- **Dependabot alerts / secrets** — aucun outil du plugin n'y touche. À ne pas
  confondre avec `Secret scanning alerts`, qui sert à `run_secret_scanning`.

## Étape 3 — Stocker le token

**Ne jamais faire taper le token dans la session Claude Code** — ni via `!`, ni
dans un fichier que l'agent lit : il repartirait dans le transcript.

Demander à l'utilisateur de le poser lui-même, hors Claude Code :

- `Win+R` -> `sysdm.cpl` -> *Paramètres système avancés* -> *Variables
  d'environnement* -> *Nouvelle* dans la section utilisateur, ou
- dans une fenêtre PowerShell séparée (pas le terminal intégré à l'app, que
  l'agent peut lire) :

  ```powershell
  [Environment]::SetEnvironmentVariable('GITHUB_PERSONAL_ACCESS_TOKEN', (Read-Host 'Token'), 'User')
  ```

  `Read-Host` demande le token à part. Ne jamais l'écrire en clair dans la
  commande : il finirait dans l'historique PowerShell
  (`ConsoleHost_history.txt`), exactement l'exposition par fichier que cette
  étape cherche à éviter.

Ne pas le remettre dans `~/.claude/settings.json`. Le gain n'est pas contre un
malware local (les deux sont lisibles sous le compte) mais contre l'exposition
accidentelle : un fichier de config se copie, se partage, se capture en image et
se fait lire par un agent.

Vérifier ensuite que `~/.claude/settings.json` ne contient plus de
`GITHUB_PERSONAL_ACCESS_TOKEN` dans son bloc `env` — en préservant les autres
clés (`NODE_EXTRA_CA_CERTS`). Supprimer tout `settings.json.bak` résiduel.

## Étape 4 — Vérifier

Claude Code hérite de l'environnement **au démarrage** : il faut le redémarrer
pour de bon (voir le piège sur le redémarrage ci-dessous). Relancer le test de
l'étape 0 : il doit renvoyer `True`.

Ensuite, tester avec `mcp__plugin_github_github__get_me`. Un 401 signifie que la
variable n'est pas vue (redémarrage oublié, ou variable posée en « système » au
lieu de « utilisateur »). Un 403 sur un dépôt précis signifie qu'il manque dans
*Only select repositories*, ou qu'une approbation admin d'organisation est en
attente.

## Pièges connus

- **Workflows est séparé de Contents.** Sans elle, tout push touchant un fichier
  sous `.github/workflows/` échoue en 403, avec un message peu explicite.
  `.github/dependabot.yml` n'est **pas** concerné (hors de `workflows/`) :
  Contents suffit.
- **Dépôts d'organisation** : les tokens fine-grained doivent être autorisés par
  l'orga et souvent approuvés par un admin. Si rien ne marche sur un repo d'orga,
  chercher là avant de suspecter les permissions. Surtout, un token est rattaché
  à **un seul** propriétaire de ressources (le compte personnel ou une orga) :
  un token du compte personnel ne couvre jamais les dépôts d'une orga, il en
  faut un par orga.
- **Le redémarrage doit être réel.** Une variable d'environnement utilisateur
  nouvellement posée n'est pas propagée aux processus déjà lancés.
  - En CLI, le terminal hôte compte : relancer Claude Code depuis le même
    terminal ne suffit pas, fermer la fenêtre et en ouvrir une nouvelle.
  - Avec l'app de bureau, fermer la fenêtre ne quitte pas l'app : elle reste
    dans la zone de notification, parfois pendant des jours. Tuer **tous** les
    `claude.exe` (Gestionnaire des tâches, onglet Détails), ou lancer
    `Stop-Process -Name claude -Force` depuis un PowerShell séparé, ce qui ferme
    aussi toutes les sessions ouvertes. Relancer ensuite depuis le menu
    Démarrer.
- **Confirmation d'identité** : avant de modifier ou régénérer un token, GitHub
  peut afficher « Confirm access » (mot de passe, passkey ou 2FA). C'est à
  l'utilisateur de la faire, jamais à l'agent.
- **Modifier sans régénérer** : pour ajuster des permissions ou ajouter un dépôt,
  ouvrir le token existant sur la page des settings et l'éditer en place. Une
  modification peut redéclencher une approbation admin côté orga.

## Étape 5 — Enregistrer l'échéance

Ce skill ne contient que la **procédure**, jamais l'**état** : la date de
renouvellement et la liste des dépôts sélectionnés sont propres à chaque machine
et à chaque personne, et n'ont donc pas leur place ici.

En fin de parcours, enregistrer ou mettre à jour une note locale contenant
uniquement :

- le nom du token, sa date de création ou de dernière régénération, et
  l'échéance (+ 90 jours)
- la liste des dépôts cochés dans *Only select repositories*

Dans Claude Code, la mémoire est rangée par projet alors que le token sert
partout : garder **une seule** note, dans la mémoire du dossier personnel
(`~/.claude/projects/<dossier personnel encodé>/memory/github-pat-config.md`,
par exemple `C--Users-<nom>` sous Windows, type `reference`, avec une ligne
dans le `MEMORY.md` du même dossier). Avant d'écrire, chercher
`~/.claude/projects/*/memory/github-pat-config.md` : une note trouvée ailleurs
se déplace à cet emplacement, avec sa ligne de `MEMORY.md`, au lieu d'être
dupliquée. Ailleurs que dans Claude Code, n'importe quelle note locale fait
l'affaire.

Si cette note n'existe pas encore — premier passage, nouvelle machine, autre
utilisateur — la créer plutôt que de considérer que c'est une erreur. Le skill
s'amorce ainsi tout seul, sans rien présupposer de l'environnement.
