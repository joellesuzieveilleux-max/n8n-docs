# Installation sur ton n8n (Hostinger)

Ce guide suppose que tu as déjà un n8n qui tourne chez Hostinger (VPS ou template n8n Hostinger).
Si ce n'est pas encore le cas, va dans le panneau Hostinger → **VPS** → installe le template
« n8n », ou installe-le via Docker. Une fois que tu accèdes à l'interface n8n dans ton navigateur,
reviens ici.

## Étape 1 — Importer les workflows

1. Ouvre ton n8n dans le navigateur.
2. En haut à droite : **⋮ (trois points) → Import from File**.
3. Importe d'abord `workflows/02-journal.json` (le journal).
4. Importe ensuite `workflows/01-agent-principal.json` (l'agent principal).

> Les deux apparaissent maintenant dans ta liste de workflows. Ils ne fonctionneront pas encore :
> il faut connecter les comptes et régler 3-4 variables. C'est l'étape suivante.

## Étape 2 — Créer les variables d'environnement

L'agent lit plusieurs réglages dans les **Variables** de n8n.

> ℹ️ Les Variables n8n (`$vars`) sont disponibles sur n8n auto-hébergé. Va dans
> **Settings (en bas à gauche) → Variables → Add variable**.

Crée ces variables :

| Nom | Valeur | À quoi ça sert |
|---|---|---|
| `AGENT_ACTIF` | `true` | Le kill switch. Mets `false` pour tout arrêter. |
| `TAVILY_API_KEY` | *(ta clé)* | Recherche web (voir `02-credentials.md`) |
| `SITE_WP_URL` | `https://tonsite.com` | L'URL de ton site WordPress (sans `/` final) |
| `MAC_TUNNEL_URL` | *(URL du tunnel)* | Pont MacBook — voir `04-pont-macbook.md` |
| `MAC_SECRET` | *(secret partagé)* | Pont MacBook — **identique** à celui du Mac |

> Si ta version de n8n n'a pas les Variables (plans communautaires anciens), tu peux remplacer
> `{{ $vars.AGENT_ACTIF }}` etc. directement par les valeurs dans les nœuds. Dis-le moi et je t'adapte les fichiers.

## Étape 3 — Connecter les comptes (credentials)

Suis le guide détaillé : **`docs/02-credentials.md`**.
En résumé, tu dois créer 4 credentials dans n8n :

- **Anthropic** (Claude) → pour le cerveau
- **Gmail OAuth2** → pour la gestion des emails
- **YouTube OAuth2** → pour la chaîne
- **Google Sheets OAuth2** → pour le journal

Puis dans chaque nœud marqué `REMPLACER_PAR_TON_ID_...`, sélectionne le bon credential dans le menu déroulant.

## Étape 4 — Relier le journal à l'agent

1. Ouvre le workflow **Agent Autonome - Principal**.
2. Clique sur le nœud **Outil: Journal**.
3. Dans le champ *Workflow*, sélectionne **Agent Autonome - Journal**.
   (Ça remplace le `REMPLACER_PAR_ID_WORKFLOW_JOURNAL`.)

## Étape 5 — Créer le Google Sheet du journal

1. Crée un Google Sheet vide nommé par ex. `Journal Agent`.
2. Dans l'onglet, ajoute une feuille nommée **Journal** avec les colonnes : `Date`, `Action`, `Details`.
3. Copie l'ID du Sheet (dans l'URL : `docs.google.com/spreadsheets/d/`**`CET_ID`**`/edit`).
4. Ouvre le workflow **Journal** → nœud **Ecrire dans Google Sheet** → colle l'ID.

## Étape 6 — Coller le cerveau

1. Workflow **Agent Autonome - Principal** → nœud **Cerveau de l'agent (AI Agent)**.
2. Ouvre **Options → System Message**.
3. Colle le contenu de `prompts/system-prompt.md`.

## Étape 7 — Premier test (en mode chat, SANS planification)

1. Ouvre le workflow principal.
2. Clique sur le nœud **Quand je parle a l'agent (Chat)** → bouton **Chat** (en bas).
3. Écris : `Présente-toi et dis-moi quels outils tu as.`
4. Vérifie qu'il répond et qu'il liste bien ses outils.
5. Teste une action douce : `Cherche sur le web les tendances YouTube de la semaine et résume.`
6. Vérifie dans le Google Sheet que le journal se remplit.

## Étape 8 — Activer le mode autonome

Quand tu es en confiance :

1. Ouvre le workflow principal.
2. Bascule l'interrupteur **Active** (en haut à droite) sur ON.
3. Le déclencheur **Reveil autonome (toutes les 6h)** prendra le relais automatiquement.

> Pour tout arrêter à tout moment : mets la variable `AGENT_ACTIF` sur `false`,
> ou désactive le workflow. L'agent s'arrête immédiatement.

## Dépannage rapide

- **« No credential »** : un nœud n'a pas son compte connecté → retourne à l'étape 3.
- **L'agent ne fait rien en autonome** : vérifie que `AGENT_ACTIF = true` et que le workflow est *Active*.
- **Erreur Anthropic** : vérifie ta clé API et que tu as du crédit sur ton compte Anthropic.
- **Le journal n'écrit pas** : vérifie l'ID du Google Sheet et que la feuille s'appelle bien `Journal`.
