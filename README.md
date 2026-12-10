# yearrun

**Ton année avec Claude, racontée avec tes propres mots. Gratuit, sans installation, et personne d'autre que Claude ne voit tes conversations.**

> **In English:** yearrun turns your Claude.ai export into a story of your year: your doubts, your sparks, what you pulled off and what you quietly dropped, told in your own words. It also shows what keeps coming back, and how Claude sees the way you write to it. Your file is read in your browser; you paste the prepared text into a Claude conversation, then paste Claude's answer back into yearrun, which lays it out. No server, nothing kept. Requires a paid Claude plan. Available in English and French: [open yearrun](https://francoisnollet.github.io/yearrun/).

**[→ Ouvrir yearrun](https://francoisnollet.github.io/yearrun/)**

![La page d'accueil de yearrun](apercu.png)

## Pourquoi

Les rétrospectives de fin d'année comptent : des minutes d'écoute, des titres, des tokens. yearrun ne compte rien. Il fait relire par Claude ce que tu lui as écrit pendant l'année, et te le rend sous forme de récit.

Ce que tu as confié à Claude en 2026, tes hésitations à 23 h, les projets lancés avec enthousiasme et ceux qui ont disparu sans un mot : tout ça forme un journal que tu as tenu sans le savoir. yearrun le fait relire pour toi.

Le résultat n'est pas toujours agréable à lire. C'est voulu : pas de bravo, pas de morale, pas de « quelle belle année ».

## Ce que tu obtiens

- **Le récit de ton année** : 15 à 25 moments, du premier au dernier mois, avec tes propres phrases. Y compris les silences : un projet qui occupe tes conversations pendant des semaines, puis plus rien.
- **Ce qui revient** : trois constats sur ce qui traverse ton année. C'est souvent la partie la plus juste, et la moins confortable.
- **Vu par Claude** : un court portrait de ta façon d'écrire à Claude. Quand tu écris, ce que tu lui confies, comment tu réagis quand ça coince. Sans rien d'intime : il est fait pour être partagé, en texte ou en image.

Tu coches les moments que tu veux bien montrer et tu les copies. Le reste reste à toi.

![Exemple de portrait « Vu par Claude » (texte inventé)](portrait.png)

*Exemple de portrait, avec un texte inventé.*

## Comment l'utiliser

Il te faut **un ordinateur** (l'export de Claude ne se fait pas depuis le téléphone) et **un compte Claude payant** (Pro ou Max) : le texte de ton année est trop long pour l'offre gratuite.

1. **Exporte tes conversations.** Sur claude.ai, clique sur ton nom en bas à gauche, puis Paramètres → Confidentialité → Exporter les données. Choisis la période « Personnalisé », du 1er janvier à aujourd'hui. Claude t'envoie un code par e-mail : entre-le, puis reclique sur Exporter.
2. **Dépose le fichier dans [yearrun](https://francoisnollet.github.io/yearrun/).** Quelques minutes après l'export, un e-mail t'annonce que tes données sont prêtes : clique, un petit fichier `.json` se télécharge (ce n'est qu'une liste de liens). Dépose-le dans yearrun, qui affiche un bouton pour télécharger tes conversations, puis dépose le fichier téléchargé (`conversations-000.zip`).
3. **Fais écrire Claude.** Clique sur « Copier mon année ». Ouvre une nouvelle conversation dans Claude, colle (Claude en fait une pièce jointe), écris **vas-y** et envoie. Choisis le meilleur modèle disponible.
4. **Colle la réponse.** Claude répond par un bloc de code : copie-le avec son bouton « Copier », reviens dans yearrun et colle-le à l'étape 04. Ton récit et ton portrait s'affichent.

Pour une autre version, écris « autre version » à Claude et recolle sa réponse.

Le lien de téléchargement de l'export n'est valable que 24 heures et ne marche qu'une fois : télécharge le fichier jusqu'au bout.

## Tes données

**Personne d'autre que Claude ne voit tes conversations.** Pas même l'auteur de yearrun.

- **Aucun serveur.** Ton fichier est ouvert dans ton navigateur. Il n'est envoyé nulle part.
- **C'est toi qui transmets tes messages à Claude**, en les collant dans une conversation, avec ton compte. Seuls tes propres messages de l'année sont copiés : pas les réponses de Claude, pas les pièces jointes.
- **Rien n'est conservé** par yearrun. Quand tu fermes la page, tout disparaît. Seul ton choix de langue est mémorisé dans ton navigateur.
- **Pas de compteur, pas de statistiques de visite** dans la page.

Le texte copié commence par les consignes données à Claude : tu peux les lire avant de coller.

## Combien ça coûte

yearrun est gratuit. Le récit est écrit par Claude dans une conversation normale, avec ton compte : ça compte dans ton usage habituel, comme une longue conversation.

## Comment ça marche

Une année de conversations ne tient pas d'un bloc dans une conversation Claude. yearrun prépare donc, dans ton navigateur, un texte qui tient : il garde tes messages de l'année, retire les copier-coller et les messages sans contenu (« ok », « merci »), puis choisit dans chaque mois les plus parlants (premiers et derniers messages des conversations, doutes, élans, questions). Les mois calmes gardent leur place, et les mois vides sont signalés : les silences font partie du récit.

Claude écrit ensuite le récit et le portrait dans un format que yearrun sait mettre en page.

## Pourquoi ce parcours en copier-coller

La première version de yearrun faisait tout dans la page : elle demandait elle-même à Claude de lire l'année, mois par mois. Mais aujourd'hui, une page Claude partagée publiquement ne peut pas appeler Claude pour un visiteur extérieur à l'organisation de son auteur. Le copier-coller contourne cette limite sans serveur et sans clé API. Et comme la page n'appelle plus Claude, elle est simplement hébergée ici, avec GitHub Pages : le code que tu lis dans ce dépôt est exactement celui qui tourne.

Cette version automatique est gardée dans [`yearrun-auto.html`](yearrun-auto.html), en attendant que les règles de partage évoluent.

## Ce que yearrun ne fait pas

- **Il ne lit pas Claude Code.** Seulement tes conversations sur claude.ai.
- **Il ne garde pas ton récit.** Copie-le ou enregistre l'image avant de fermer la page.
- **Il ne fait pas de statistiques.** Pour ça, il existe d'autres outils.

## La famille -run

- [**startrun**](https://github.com/Francoisnollet/startrun) : avant de commencer avec Claude Code, poser les règles.
- [**diagrun**](https://github.com/Francoisnollet/diagrun) : pendant, comprendre où partent tes tokens.
- [**shiprun**](https://github.com/Francoisnollet/shiprun) : avant de publier, repérer ce qui traîne.
- **yearrun** : en fin d'année, relire ce que tu as vécu.

## Signaler un problème ou une idée

Ouvre une « issue » sur ce dépôt. Décris ce qui s'est passé et l'étape concernée, **sans coller le contenu de tes conversations**.

## Un coup de pouce

Si yearrun t'a parlé, une étoile sur GitHub (bouton « Star », en haut de cette page) aide à le faire connaître. Et si tu partages ton portrait « Vu par Claude », c'est encore mieux.

## Licence

MIT. Fait par François Nollet, construit avec Claude (Anthropic).
