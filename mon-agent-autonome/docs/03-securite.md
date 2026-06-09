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
- **Permissions Gmail minimales** : tu peux limiter l'agent à *lire + brouillons* au départ
  (ne pas activer l'envoi réel) le temps de tester. Dis-moi si tu veux cette version « lecture seule ».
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

## Extension MacBook (optionnelle, étape suivante)

Aujourd'hui l'agent tourne **dans le cloud** (Hostinger) — donc il est autonome 24/7 mais il n'a
**pas** accès à ton Mac. Si tu veux qu'il agisse aussi **localement** (ouvrir des apps, lire/écrire
des fichiers sur le Mac, lancer des scripts), il y a deux approches :

1. **n8n local en plus** : installer un second n8n directement sur le Mac, qui reçoit des ordres du
   n8n Hostinger via webhook et exécute des commandes locales. Puissant mais demande que le Mac soit allumé.
2. **Petit pont local** : un mini-service sur le Mac (ex. un workflow n8n local, ou un script qui
   écoute un webhook sécurisé) qui exécute des tâches précises et autorisées.

⚠️ Donner à un agent autonome un accès *shell* complet à ton Mac est puissant **et risqué**. Si on
fait ça, on le cadrera très étroitement (liste blanche de commandes autorisées, pas de `rm`, etc.).

**Dis-moi si tu veux qu'on ajoute la brique MacBook**, et avec quel niveau d'accès (fichiers
seulement ? apps ? scripts ?). Je te construirai la partie locale en conséquence.
