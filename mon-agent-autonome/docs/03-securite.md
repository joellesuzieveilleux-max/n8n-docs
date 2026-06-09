# Sécurité, kill switch & bonnes pratiques ⚠️

Tu as choisi le mode **pleinement autonome**. Lis cette page en entier — c'est 5 minutes qui
peuvent t'éviter un email gênant envoyé tout seul ou une vidéo publiée par erreur.

## Le risque, dit honnêtement

Un agent autonome qui a accès à **ton Gmail**, **ta chaîne YouTube** et **ton site** peut, s'il se
trompe ou s'il est mal cadré :

- envoyer un email à la mauvaise personne,
- publier un contenu non relu,
- supprimer/archiver des messages,
- consommer du crédit API.

Aucun de ces risques n'est dramatique **si** tu gardes les garde-fous ci-dessous. Ne les enlève
pas tant que tu n'as pas plusieurs semaines de recul.

## Les 3 garde-fous intégrés

### 1. Le Kill Switch (`AGENT_ACTIF`)
Une variable n8n. Tant qu'elle vaut `true`, l'agent tourne. Mets-la à `false` →
le nœud *Kill Switch* bloque tout, immédiatement, pour le chat **et** le réveil planifié.
> C'est ton bouton rouge. Garde-le en tête.

### 2. Le Journal obligatoire
Le system prompt impose à l'agent d'**écrire dans le Google Sheet AVANT toute action sensible**
(email envoyé, publication, suppression). Tu as donc une trace horodatée de tout.
> Prends l'habitude de jeter un œil au Sheet chaque jour la première semaine.

### 3. Publication en brouillon par défaut
Articles WordPress et vidéos YouTube sont créés en **brouillon**. L'agent ne « publie » réellement
que si tu le lui demandes explicitement. Tu gardes la main sur le dernier clic.

## Recommandations supplémentaires

- **Compte Google dédié ?** Si possible, fais pointer l'agent vers un compte Gmail/YouTube
  *secondaire* ou une boîte de gestion, plutôt que ton compte perso principal, au début.
- **Gmail verrouillé (déjà fait)** : l'agent n'a que *lecture + brouillons*. Aucun outil d'envoi
  n'est branché, donc il ne **peut pas** envoyer d'email tout seul, même s'il le voulait. Tu relis
  et tu envoies. Quand tu seras en confiance, dis-moi si tu veux activer l'envoi autonome.
- **Budget Anthropic** : mets une limite de dépense (*spend limit*) dans la console Anthropic.
- **Plafond de fréquence** : le réveil est réglé sur 6h. Ne descends pas trop bas (coûts + quotas).
- **Relis le journal** régulièrement les premières semaines.

## Procédure d'urgence (si l'agent dérape)

1. Variable `AGENT_ACTIF` → `false` (arrêt immédiat).
2. Désactive le workflow principal (interrupteur *Active* → OFF).
3. Si besoin, révoque l'accès OAuth depuis https://myaccount.google.com/permissions
   et régénère ta clé Anthropic.
4. Regarde le Google Sheet pour comprendre ce qui s'est passé, puis ajuste le system prompt.

---

## Brique MacBook (incluse)

La brique MacBook est **fournie** dans ce kit (`workflows/03-pont-macbook.json` +
`docs/04-pont-macbook.md`). Elle permet à l'agent d'agir **localement** sur ton Mac, mais de façon
très cadrée :

- **Aucun accès shell libre.** L'agent ne peut appeler que des **actions nommées** d'une liste
  blanche (lister/lire des fichiers, ouvrir une app, écrire une note…).
- **Sandbox.** Tout est confiné au dossier `~/AgentAutonome`. Pas de `rm`, pas de `sudo`.
- **Secret partagé.** Le pont n'accepte que les requêtes portant le bon `MAC_SECRET`.
- **Argument nettoyé** des caractères shell dangereux avant exécution.

⚠️ Si tu veux élargir les capacités locales (ex. lancer un script précis), édite la liste blanche
dans le nœud **Liste blanche (securite)** du workflow du pont — et garde toujours la règle : pas de
commande destructrice, tout dans la sandbox. Demande-moi et je t'écris l'ajout proprement.
