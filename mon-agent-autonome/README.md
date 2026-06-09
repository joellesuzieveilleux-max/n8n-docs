# 🤖 Mon Agent Autonome (n8n + Claude)

Kit de démarrage pour un **agent personnel autonome** qui tourne sur ton n8n hébergé chez Hostinger.
Il peut faire de la recherche web, gérer ton Gmail, ta chaîne YouTube, ton site web, et automatiser n8n —
le tout piloté par Claude (Anthropic).

## 🧠 Comment ça marche

```
   ┌──────────────────┐      ┌─────────────────────┐
   │  Chat (tu parles)│      │  Réveil planifié    │
   │  à l'agent       │      │  (toutes les 6h)    │
   └────────┬─────────┘      └──────────┬──────────┘
            │                           │
            └────────────┬──────────────┘
                         ▼
            ┌────────────────────────┐
            │  Kill Switch           │   ← variable AGENT_ACTIF
            │  (true = autorisé)     │      (mets "false" pour tout couper)
            └───────────┬────────────┘
                        ▼
            ┌────────────────────────┐
            │  Cerveau (AI Agent)    │── Modèle: Claude (Anthropic)
            │                        │── Mémoire: 30 derniers messages
            └───────────┬────────────┘
                        │ (outils)
   ┌────────┬───────┬───────┬────────┬─────────┬────────┬────────┐
   ▼        ▼       ▼       ▼        ▼         ▼        ▼        ▼
 Recherche Gmail  Gmail  YouTube  Site Web  MacBook  Journal
  (Tavily) lecture brouil.        WordPress  (pont    (audit)
                                             local)
```

- **Cerveau** : le nœud *AI Agent* de n8n, branché sur **Claude**. C'est lui qui décide.
- **Outils** : chaque capacité est un outil que l'agent peut appeler tout seul.
- **Journal** : chaque action sensible est écrite dans un Google Sheet **avant** d'être exécutée → traçabilité totale.
- **Kill Switch** : une variable `AGENT_ACTIF`. Mets-la à `false` et l'agent s'arrête net.

## 📁 Contenu du kit

| Fichier | Rôle |
|---|---|
| `workflows/01-agent-principal.json` | Le workflow principal à importer dans n8n (Hostinger) |
| `workflows/02-journal.json` | Le sous-workflow d'audit (journal + traçabilité) |
| `workflows/03-pont-macbook.json` | Le pont local à importer dans un n8n sur ton Mac |
| `prompts/system-prompt.md` | Le « cerveau » : les règles de comportement de l'agent |
| `docs/01-installation-hostinger.md` | Installation pas-à-pas sur ton n8n Hostinger |
| `docs/02-credentials.md` | Comment connecter Gmail, YouTube, WordPress, Claude, Tavily |
| `docs/03-securite.md` | Sécurité, kill switch, bonnes pratiques (⚠️ à lire) |
| `docs/04-pont-macbook.md` | Brique MacBook : agir localement sur ton Mac |

## 🚀 Démarrage rapide

1. **Lis** `docs/03-securite.md` (5 min — important, l'agent est pleinement autonome).
2. **Suis** `docs/01-installation-hostinger.md` pour importer les workflows.
3. **Connecte** tes comptes en suivant `docs/02-credentials.md`.
4. **Colle** le contenu de `prompts/system-prompt.md` dans le nœud *Cerveau de l'agent*.
5. **Teste** d'abord en mode chat avant d'activer le réveil planifié.

## ⚠️ Avant de commencer

Tu as choisi le mode **pleinement autonome**. C'est puissant mais ça veut dire que l'agent peut
envoyer des emails et publier sans te demander. J'ai donc intégré 3 garde-fous :

1. **Journal obligatoire** avant chaque action sensible (tu vois tout dans un Google Sheet).
2. **Publication en brouillon par défaut** (articles et vidéos).
3. **Kill switch** (`AGENT_ACTIF`) pour tout arrêter en 2 secondes.

Je recommande de garder ces garde-fous au moins les premières semaines, le temps de prendre confiance.

## 🖥️ Autonomie sur le MacBook ✅

Comme ton n8n tourne sur Hostinger (dans le cloud), l'agent est autonome **côté serveur** : il
tourne 24/7 même MacBook éteint.

**En plus**, la brique MacBook (incluse) lui permet d'agir **localement sur ton Mac** : lister/lire
des fichiers, ouvrir des apps, écrire des notes — via une **liste blanche** stricte de commandes
(aucun accès shell libre, tout est confiné à un dossier `~/AgentAutonome`). Installe-la en suivant
**`docs/04-pont-macbook.md`**. Le Mac doit être allumé pour cette partie ; le reste tourne dans le cloud.
