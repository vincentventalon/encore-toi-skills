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
| Le comptoir | retrouve un client par son nom, son numéro de carte ou son téléphone, compte son passage du jour, corrige un solde avec une raison que le client peut lire, prend un cadeau, valide un bon, crée une carte, corrige un nom ou un numéro. |
| Les chiffres et les clients | te dit comment va ta carte sur 7, 30 ou 90 jours, qui revient et qui ne revient plus, qui est à un passage d'un cadeau, et t'explique le solde d'un client ligne par ligne. Lecture seule. |
| Les cartes et leurs cadeaux | te montre ce que donne chaque carte, change ce que rapporte un passage ou un euro, ajoute un cadeau, le modifie, le retire ou le remet. |
| Les avis et les relances | te dit ce que tes clients écrivent, suit la satisfaction mois par mois, marque un avis comme traité, et te montre ce que tes relances automatiques envoient. |

Rien n'est écrit sans ton « oui » sur ce qui va changer. Et rien n'est jamais envoyé à tes clients :
aucun outil n'écrit un message, une offre ou un mail.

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
Applications reliées → Couper.

## Ce que le serveur d'Encore toi ! peut faire

Le plugin déclare le serveur MCP d'Encore toi ! (`https://api.encoretoi.fr/mcp`). Ses 28 outils
agissent sur ton vrai établissement et sur les vraies cartes de tes clients, avec les droits de ton
compte. Les voici tous, en clair.

**Lire** (ne change rien) : tes ensembles, ton tableau de bord, tes clients, la fiche d'un client,
son solde, son historique et ses bons, tes segments de clients, tes cartes et leurs règles, tes
cadeaux, tes avis et leurs statistiques, tes relances automatiques et leurs textes, les ventes
envoyées par ta caisse (`ensemblesListTool`, `dashboardGetTool`, `customersListTool`,
`customerGetTool`, `customerBalanceTool`, `customerHistoryTool`, `vouchersListTool`,
`segmentsListTool`, `programsListTool`, `programGetTool`, `rewardsListTool`, `reviewsListTool`,
`reviewGetTool`, `reviewsStatsTool`, `remindersListTool`, `reminderGetTool`, `salesListTool`).
Le mail, le téléphone entier et la date de naissance d'un client ne sortent jamais : la fiche donne
les quatre derniers chiffres du téléphone.

**Écrire sur la carte d'un client** :

- créer une carte avec un prénom et un téléphone : rien n'est envoyé au client, l'équipe lui remet
  sa carte (`customerCreateTool`) ;
- corriger un prénom, un nom ou un téléphone : l'ancienne valeur est écrasée
  (`customerUpdateTool`) ;
- compter le passage du jour : aucun outil ne l'annule (`visitAddTool`) ;
- ajouter au solde ou en retirer, avec une raison que le client lit dans son historique
  (`pointsAdjustTool`) ;
- prendre un cadeau : son coût quitte le solde et un bon est créé (`rewardTakeTool`) ;
- valider un bon : le cadeau est remis, le bon ne marche plus (`voucherRedeemTool`).

Un passage ou une correction met à jour la carte sur le téléphone du client, comme au comptoir ; un
client qui l'a accepté peut être prévenu qu'il change de ligue.

**Changer tes réglages** (vu par tous les clients de la carte) : le nom d'une carte et ce qu'elle
donne, par passage, par euro, à l'inscription, pour un parrainage, et les jours où ses cadeaux se
récupèrent (`programUpdateTool`) ; ajouter un cadeau, le modifier, le retirer ou le remettre
(`rewardCreateTool`, `rewardUpdateTool`, `rewardStatusTool`).

**Tes avis** : marquer un avis comme traité ; aucune réponse n'est envoyée au client
(`reviewHandleTool`).

**Envoyer à tes clients** : aucun outil n'écrit un message, une offre, une newsletter ou un mail,
ni n'allume ou n'éteint une relance. Ça se décide dans ton espace Encore toi !.

**Supprimer** : aucun outil ne supprime, ne fusionne ni n'exporte tes clients, et aucun ne supprime
un cadeau (il se retire, et se remet).

**Payer et changer les accès** : aucun outil ne paie, ne touche ton abonnement, ton équipe ou tes
clés d'API.

**Ce qui attend ton « oui »** : toute écriture. Le serveur demande à l'agent de montrer ce qui va
changer (qui, quoi, combien) et d'attendre ton accord avant d'appeler un outil qui écrit.
Le détail de chaque outil : [la référence](https://encoretoi.fr/docs/mcp/tools?utm_source=github&utm_medium=readme&utm_campaign=encore-toi-skills).

Fait par [Vincent Ventalon](https://vincentventalon.com). MIT.
