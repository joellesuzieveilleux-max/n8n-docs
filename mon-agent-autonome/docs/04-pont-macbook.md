# Brique MacBook — le pont local 🖥️

Par défaut, l'agent tourne dans le cloud (Hostinger) et n'a **pas** accès à ton Mac. Cette brique
ajoute un **pont local sécurisé** : un petit n8n installé sur ton Mac qui exécute uniquement des
**commandes en liste blanche**, déclenché par ton agent Hostinger.

```
   Agent (Hostinger, cloud)
        │  HTTPS + secret partagé
        ▼
   Tunnel sécurisé (cloudflared)
        │
        ▼
   n8n LOCAL sur le Mac
        │  vérifie le secret → liste blanche → exécute
        ▼
   Ton MacBook (dossier sandbox ~/AgentAutonome)
```

## ⚠️ Principe de sécurité

L'agent **ne reçoit jamais** un accès shell libre. Il ne peut appeler que des **actions nommées**
(ex. `lister_fichiers`, `ouvrir_app`) définies dans la liste blanche du workflow
`03-pont-macbook.json`. Tout le reste est refusé. Aucune commande destructrice (`rm`, `sudo`…),
et tout est confiné au dossier `~/AgentAutonome`.

## Étape 1 — Installer n8n sur le Mac

Le plus simple, avec Node.js installé (https://nodejs.org) :

```bash
# Installer n8n globalement
npm install -g n8n

# Definir le secret partagé et le dossier sandbox, puis lancer n8n
export MAC_SECRET="choisis-un-secret-long-et-aleatoire"
mkdir -p ~/AgentAutonome
n8n start
```

n8n local s'ouvre sur http://localhost:5678. Crée ton compte local.

> Pour que `MAC_SECRET` soit permanent, ajoute la ligne `export MAC_SECRET=...` à ton
> `~/.zshrc`. Pour que n8n démarre tout seul au boot du Mac, voir l'étape 4.

## Étape 2 — Importer le pont

1. Dans le n8n **local** (localhost:5678) : **⋮ → Import from File**.
2. Importe `workflows/03-pont-macbook.json`.
3. **Active** le workflow (interrupteur en haut à droite).

## Étape 3 — Exposer le webhook au cloud (tunnel)

Ton n8n Hostinger doit pouvoir joindre ton Mac. On utilise un tunnel Cloudflare (gratuit, sécurisé) :

```bash
# Installer cloudflared
brew install cloudflared

# Ouvrir un tunnel vers le n8n local
cloudflared tunnel --url http://localhost:5678
```

Cloudflared affiche une URL du type `https://xxxx-xxxx.trycloudflare.com`. **Copie-la.**

> Alternative : `ngrok http 5678`. Pour un usage permanent, configure un tunnel Cloudflare nommé
> (avec un sous-domaine fixe) plutôt que le tunnel éphémère ci-dessus.

## Étape 4 — Brancher l'agent Hostinger sur le Mac

Dans ton n8n **Hostinger**, crée 2 variables (**Settings → Variables**) :

| Variable | Valeur |
|---|---|
| `MAC_TUNNEL_URL` | l'URL du tunnel (ex. `https://xxxx.trycloudflare.com`) |
| `MAC_SECRET` | **le même secret** que sur le Mac |

Le nœud **Outil: MacBook (pont local)** de l'agent principal les utilise déjà. Rien d'autre à câbler.

## Étape 5 — Tester

Dans le chat de l'agent Hostinger :

```
Sur mon Mac, liste les fichiers du dossier racine de l'agent.
```

L'agent doit appeler l'action `lister_fichiers` → tu vois le contenu de `~/AgentAutonome`.
Teste aussi : `Ouvre l'application Notes sur mon Mac.` (action `ouvrir_app`).

## Les actions disponibles (liste blanche)

| Action | Effet | Type |
|---|---|---|
| `lister_fichiers` | `ls` dans la sandbox | lecture |
| `lire_fichier` | affiche un fichier de la sandbox | lecture |
| `espace_disque` | espace disque | lecture |
| `date_heure` | date/heure du Mac | lecture |
| `creer_dossier` | crée un dossier dans la sandbox | écriture |
| `ecrire_note` | ajoute une ligne à `notes.txt` | écriture |
| `ouvrir_app` | ouvre une app (ex. `Safari`) | action |
| `ouvrir_url` | ouvre une URL dans le navigateur | action |

> **Pour ajouter une capacité** (ex. lancer un script précis), édite le nœud
> **Liste blanche (securite)** du workflow `03-pont-macbook.json` et ajoute une entrée. Garde la règle :
> jamais de commande destructrice, toujours confinée à la sandbox. Dis-moi ce que tu veux ajouter
> et je te l'écris proprement.

## Lancer n8n local automatiquement au démarrage du Mac (optionnel)

Crée `~/Library/LaunchAgents/com.agent.n8n.plist` avec un `launchd` qui lance `n8n start`.
Demande-moi le fichier `.plist` exact si tu veux cette mise en place.

## Limites à connaître

- Le Mac doit être **allumé et connecté** pour que cette brique réponde (sinon l'agent continue
  ses autres tâches cloud normalement).
- Le tunnel éphémère change d'URL à chaque redémarrage — pour du permanent, configure un tunnel
  Cloudflare nommé (sous-domaine fixe).
