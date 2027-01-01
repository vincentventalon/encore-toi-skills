# Encore toi ! pour Claude Code

Le plugin Claude Code d'**[Encore toi !](https://encoretoi.fr/?utm_source=github&utm_medium=readme&utm_campaign=encore-toi-skills)**,
la carte de fidélité des bars, des restaurants et des cafés, au nom de l'établissement : tes clients
la gardent dans Apple Wallet, dans Google Wallet ou sur une page de leur téléphone, et ton équipe la
scanne au comptoir. Tu demandes à Claude ce que tu veux savoir ou faire, il passe par Encore toi !.

Une seule skill, `encore-toi`, qui sait tout faire. Dans Claude Code : `/encore-toi:encore-toi`, ou
dis simplement ce que tu veux (« comment va ma carte ce mois-ci ? », « retrouve Camille et compte
son passage »). Elle lit le chapitre qui correspond à ta demande, pas plus.

| Chapitre | Ce qu'il fait |
|---|---|
| Le comptoir | retrouve un client, compte son passage, son achat, sa séance ou son repas, corrige un solde avec une raison que le client peut lire, donne un cadeau, valide un bon, défait le dernier geste, crée une carte ou corrige une fiche. |
| Les chiffres et les clients | te dit comment va ta carte, qui revient et qui ne revient plus, t'explique un solde ligne par ligne, retrouve une vente ; trie les doublons, anonymise ou efface un client. |
| Les cartes et leurs cadeaux | crée une carte de fidélité, règle ce qu'elle donne, ses cadeaux, son dessin, ses ligues, ses badges et le top 10 du mois. |
| Les offres et les messages | crée une offre ou une promotion, écrit à tes clients après un aperçu, règle et allume une relance ou la newsletter, prévient d'un changement de règle. |
| Les événements | ajoute une soirée ou un rendez-vous régulier, avec sa photo, le change, le montre, le cache ou l'efface. |
| Les avis | te dit ce que tes clients écrivent, suit la satisfaction mois par mois, marque un avis comme traité, règle l'enquête. |
| Le lieu | règle le nom, le contact, les couleurs, le logo, les adresses, les formulaires, les flyers, l'équipe, les caisses et les webhooks. |

La skill te demande ton « oui » avant chaque changement. Pour un message à tes clients, tu vois d'abord
le texte et le nombre de personnes. Le serveur, lui, ne peut pas vérifier ce « oui » : garde la demande de
permission de Claude pour les outils qui écrivent.

## Installer

Dans Claude Code :

```text
/plugin marketplace add vincentventalon/encore-toi-skills
/plugin install encore-toi@encore-toi
```

Pour les mises à jour : `/plugin marketplace update encore-toi`.

## Dans les autres outils

Le dépôt porte aussi la fiche du même plugin pour d'autres outils. Chacun apporte la skill et le
serveur MCP d'Encore toi !, et te demande de te connecter à ton compte dans le navigateur la
première fois qu'il s'en sert. Aucune clé à copier.

| Outil | Fiche dans ce dépôt | Comment l'ajouter |
|---|---|---|
| Claude (claude.ai, Desktop, mobile) | aucune : le connecteur est dans l'annuaire | [claude.ai/directory/encore-toi](https://claude.ai/directory/encore-toi) |
| ChatGPT | aucune : un serveur MCP personnalisé | [le pas à pas](https://encoretoi.fr/docs/mcp/chatgpt?utm_source=github&utm_medium=readme&utm_campaign=encore-toi-skills) |
| Gemini CLI | `gemini-extension.json` | l'extension s'installe depuis l'adresse de ce dépôt |
| Cursor | `.cursor-plugin/plugin.json` | comme plugin local, ou le serveur seul dans **MCP** |
| Antigravity | `.antigravity-plugin/plugin.json`, `mcp_config.json` | depuis **Plugins**, avec l'adresse de ce dépôt |

Le pas à pas de chaque outil est dans [la documentation](https://encoretoi.fr/docs/mcp?utm_source=github&utm_medium=readme&utm_campaign=encore-toi-skills).

## Brancher le serveur dans un autre client MCP

Tout client qui parle MCP en Streamable HTTP avec OAuth branche le serveur d'Encore toi ! par son
adresse, sans clé. Pour un client qui lit un fichier de configuration :

```json
{
  "mcpServers": {
    "encore-toi": {
      "type": "http",
      "url": "https://api.encoretoi.fr/mcp"
    }
  }
}
```

La connexion à ton compte se fait dans le navigateur au premier appel : tu coches les ensembles
(tes établissements) que la connexion peut atteindre.

## Brancher Encore toi !

Il te faut un compte Encore toi ! avec au moins un établissement
([en créer un](https://encoretoi.fr/?utm_source=github&utm_medium=readme&utm_campaign=encore-toi-skills)).

La skill passe seulement par le serveur MCP d'Encore toi !, que le plugin déclare lui-même
(`https://api.encoretoi.fr/mcp`, connexion OAuth avec ton compte, aucune clé à copier). Dans Claude
Code, `/mcp` lance la connexion ; dans les apps Claude, c'est dans Réglages → Connecteurs.

C'est la seule adresse que le plugin contacte. Il ne contient ni script ni hook, et sa skill ne
lance aucune commande et n'écrit aucun fichier sur ta machine.
[Politique de confidentialité](https://encoretoi.fr/confidentialite).

Tu coupes l'accès quand tu veux, dans ton espace Encore toi ! : Paramètres → Agents IA et MCP →
Applications reliées → Couper. Un webhook ajouté, une relance ou la newsletter allumée continuent
jusqu'à ce que tu les éteignes aussi.

## Ce que le serveur d'Encore toi ! peut faire

Le plugin déclare le serveur MCP d'Encore toi ! (`https://api.encoretoi.fr/mcp`). Ses 91 outils
agissent sur ton vrai établissement et sur les vraies cartes de tes clients, avec les droits que
l'écran d'accord t'affiche. Chacun fait une seule chose : créer un événement, le changer, l'effacer.
En clair :

**Lire** (ne change rien) : tes ensembles, tes chiffres et tes analyses, tes clients, leur fiche, leur
solde, leur historique et leurs bons, tes cartes, tes cadeaux, tes offres, tes événements, tes avis,
tes messages, tes relances et ta newsletter, tes formulaires, ton équipe, tes caisses et leurs ventes.
Le mail, le téléphone entier et la date de naissance d'un client ne sortent jamais : la fiche donne
les quatre derniers chiffres du téléphone. Le mail de connexion de ton équipe, lui, t'est montré.

**Écrire sur la carte d'un client** : compter un passage, un achat, une séance ou un repas, corriger un
solde, donner ou retirer un cadeau, valider un bon. Le dernier geste se défait pendant dix minutes. La
carte se met à jour sur le téléphone du client, comme au comptoir ; un client qui l'a accepté peut être
prévenu qu'il change de ligue.

**Tenir tes clients** : créer une carte (avec un mail, le client en reçoit un pour le confirmer),
corriger une fiche, fusionner deux fiches, anonymiser ou effacer un client. **Fusionner, anonymiser et
effacer sont définitifs.**

**Changer ton établissement** (vu par tes clients) : tes cartes, tes cadeaux, tes offres, tes
promotions, tes événements, tes formulaires, ton nom, ton contact, tes couleurs, ton logo, l'enquête
des avis.

**Envoyer à tes clients** : un message, une annonce, un numéro de la newsletter, un avis de changement
de règle, et les relances que tu allumes. Un premier outil montre le texte et le nombre de personnes, un
second envoie, seulement avec ce nombre. Une relance ou la newsletter, une fois allumée, part ensuite
toute seule. **Ce qui est parti ne se reprend pas.** Un mail à une seule personne part tout de suite, sans
aperçu : le lien d'une carte perdue, la carte créée avec un mail. Messages, annonces et
newsletter ne vont qu'aux clients qui l'ont accepté ; un avis de changement de règle et les relances sur
la carte elle-même peuvent aller à tous les mails confirmés.

**Changer les accès** : inviter un serveur ou un responsable par mail, changer son rôle, le retirer ;
relier une caisse ; ajouter un webhook, qui envoie les noms, mails et téléphones de tes clients à
l'adresse que tu donnes ; couper une application ou une clé d'API.

**Ce qu'aucun outil ne fait** : montrer un mot de passe, une clé, un secret ou un lien personnel,
nommer un patron, payer, changer d'offre, importer ou exporter le fichier de tes clients. L'agent te
donne la page de ton espace où tu le fais toi-même.

**Ce qui s'efface** : sans confirmation, l'outil dit seulement ce qui serait perdu ; avec, il efface. Fusionner
deux fiches se fait en une fois.

**Ton « oui »** : le serveur demande à l'agent de montrer ce qui va changer (qui, quoi, combien) et d'attendre
ton accord avant d'écrire, mais il ne peut pas le vérifier. Il bloque deux choses : un envoi à un groupe sans
le nombre de personnes de l'aperçu, et un effacement sans confirmation. Le reste se fait au premier appel.
Le détail de chaque outil : [la référence](https://encoretoi.fr/docs/mcp/tools?utm_source=github&utm_medium=readme&utm_campaign=encore-toi-skills).

Fait par [Vincent Ventalon](https://vincentventalon.com). MIT.
