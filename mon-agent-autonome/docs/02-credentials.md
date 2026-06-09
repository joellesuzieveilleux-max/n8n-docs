# Connecter les comptes (credentials)

Tu dois créer 4 connexions dans n8n. Pour chacune : **n8n → Credentials → Add Credential**.

---

## 1. Anthropic (Claude) — le cerveau

1. Va sur https://console.anthropic.com → **API Keys** → *Create Key*.
2. Copie la clé (`sk-ant-...`).
3. Dans n8n : *Add Credential* → cherche **Anthropic API** → colle la clé.
4. Vérifie que ton compte Anthropic a du crédit (Billing).

> Modèle utilisé par défaut dans le workflow : `claude-opus-4-8` (le plus capable).
> Pour réduire les coûts, tu peux le changer en `claude-sonnet-4-6` dans le nœud
> **Modele Claude (Anthropic)** → champ *Model*.

---

## 2. Gmail (OAuth2)

> Le plus simple : utiliser le connecteur Google de n8n.
> ℹ️ **Mode verrouillé** : l'agent n'a que la **lecture** et la **création de brouillons** —
> il ne peut pas envoyer d'email. C'est imposé au niveau des outils (aucun outil « envoyer »
> n'est branché), pas seulement par le prompt.

1. Dans n8n : *Add Credential* → **Gmail OAuth2 API**.
2. n8n affiche une **URL de redirection** (OAuth Redirect URL) — garde-la.
3. Va sur https://console.cloud.google.com :
   - Crée un projet (ou réutilise-en un).
   - **APIs & Services → Library** → active **Gmail API**.
   - **OAuth consent screen** → configure (type *External*, ajoute ton email comme utilisateur test).
   - **Credentials → Create Credentials → OAuth client ID** → type *Web application*.
   - Dans *Authorized redirect URIs*, colle l'URL de redirection donnée par n8n.
   - Copie le **Client ID** et le **Client Secret**.
4. Reviens dans n8n, colle Client ID + Secret, puis **Connect / Sign in with Google**.
5. Autorise l'accès Gmail.

---

## 3. YouTube (OAuth2)

Même logique que Gmail, dans le même projet Google Cloud :

1. **APIs & Services → Library** → active **YouTube Data API v3**.
2. Dans n8n : *Add Credential* → **YouTube OAuth2 API**.
3. Réutilise le même Client ID/Secret (ajoute l'URL de redirection YouTube de n8n dans Google Cloud).
4. **Connect** → autorise l'accès à ta chaîne.

> ⚠️ La publication de vidéos via API a des quotas YouTube. Pour commencer, l'agent lit les stats
> et prépare titres/descriptions ; l'upload massif demande d'augmenter le quota côté Google.

---

## 4. Google Sheets (OAuth2) — le journal

1. **APIs & Services → Library** → active **Google Sheets API** + **Google Drive API**.
2. Dans n8n : *Add Credential* → **Google Sheets OAuth2 API**.
3. Réutilise le projet Google Cloud (ajoute l'URL de redirection Sheets).
4. **Connect** → autorise.

---

## 5. Recherche Web (Tavily)

J'ai câblé la recherche sur **Tavily** — c'est conçu spécifiquement pour les agents IA :
résultats propres, déjà résumés, prêts à être consommés par Claude.

1. Va sur https://tavily.com → crée un compte → récupère ta **API key** (`tvly-...`).
   (Il existe un palier gratuit généreux pour démarrer.)
2. Mets-la dans la variable n8n `TAVILY_API_KEY` (voir `01-installation-hostinger.md`, étape 2).

> Alternative possible : Brave Search, SerpAPI, Google Custom Search.
> Dis-moi si tu veux changer et je réadapte le nœud **Outil: Recherche Web (Tavily)**.

---

## 6. Site Web WordPress

Le nœud **Outil: Site Web** publie via l'API REST WordPress.

1. Sur ton WordPress : **Utilisateurs → Profil → Application Passwords** → crée un mot de passe d'application.
2. Dans n8n : *Add Credential* → **Header Auth** :
   - *Name* : `Authorization`
   - *Value* : `Basic ` + (ton `utilisateur:motdepasse_application` encodé en base64).
3. Relie ce credential au nœud **Outil: Site Web (WordPress)**.
4. Renseigne la variable `SITE_WP_URL` avec l'URL de ton site.

> Si ton site n'est pas WordPress, dis-moi sur quelle plateforme il tourne et j'adapte le nœud.

---

## Récap — ce qu'il faut remplacer dans les workflows

Cherche les marqueurs `REMPLACER_PAR_...` dans les fichiers JSON (ou directement dans n8n après import) :

| Marqueur | Où | Quoi mettre |
|---|---|---|
| `REMPLACER_PAR_TON_ID_ANTHROPIC` | nœud Modèle Claude | credential Anthropic |
| `REMPLACER_PAR_TON_ID_GMAIL` | nœud Outil: Gmail | credential Gmail |
| `REMPLACER_PAR_TON_ID_YOUTUBE` | nœud Outil: YouTube | credential YouTube |
| `REMPLACER_PAR_ID_WORKFLOW_JOURNAL` | nœud Outil: Journal | workflow « Journal » |
| `REMPLACER_PAR_ID_GOOGLE_SHEET` | workflow Journal | ID du Google Sheet |
| `REMPLACER_PAR_ID_GOOGLE_SHEETS` | workflow Journal | credential Google Sheets |

> 💡 En pratique, le plus simple est de **ne pas éditer le JSON à la main** : importe les workflows,
> puis dans chaque nœud, sélectionne le bon credential/workflow dans le menu déroulant. n8n gère les IDs.
