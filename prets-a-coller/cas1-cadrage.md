# Cas 1 · Cadrage : prêt à coller

À la fin de ce cas, vous aurez **une phrase**. Elle servira au cas 2, pour faire la maquette.

Fichiers à joindre :

- [`cabinet.md`](../donnees/cabinet.md)
- [`avis-patients.md`](../donnees/avis-patients.md)
- [`notes-secretariat.md`](../donnees/notes-secretariat.md)

## 1. Le v0

Ce prompt de départ n'est pas un modèle : il est là pour être critiqué.

Nouvelle conversation. Collez ce texte, **joignez les fichiers**, envoyez.

```text
Trigger
En tant que responsable produit, je souhaite aider les équipes à comprendre les objectifs business d'un projet et informer sur les pains utilisateurs actuels.

Commands / Instructions
Analyse notre base de connaissance (les documents fournis : avis patients, notes du secrétariat, fiche cabinet). Analyse et identifie les occurrences les plus citées.

Output
Dans un tableau, liste les 10 optimisations possibles avec des niveaux de criticité.

Exigence
N'invente rien. Réponds en 300 mots maximum.

Voici nos documents. Fais le cadrage du projet.
```

## 2. Claude cherche les manques

**Même conversation.** Collez, envoyez.

```text
Relis les fichiers joints un par un et compare-les à ta réponse. Qu'est-ce qui manque, ou que ta réponse déforme ?
Regroupe les points par personne concernée. Pour chacun, cite la phrase exacte et le fichier.
Ne classe pas par importance et ne propose pas de solution : c'est nous qui décidons.
S'il ne manque rien, dis-le. Réponds en 200 mots maximum.
```

Pas besoin de lire les trois fichiers en détail : Claude vous apporte les phrases utiles. Ce qui est grave, c'est vous qui le dites.

Claude ne retrouve que ce qui est écrit dans les fichiers, et sa liste change d'un lancement à l'autre.

## 3. Vous choisissez, vous écrivez une phrase

Choisissez à deux **un seul point grave** pour ce cabinet. Vous hésitez ? Qu'est-ce que Nathalie, la secrétaire, contesterait ?

Écrivez-le en une phrase ou deux, sur ce modèle :

> [Le problème]. Le patient doit [pouvoir faire quoi, ou savoir quoi, et quand].

Exemple : « Beaucoup de patients ne savent pas s'il leur faut un kiné ou un ostéo. Le patient doit pouvoir répondre “je ne sais pas” dès le premier écran. »

**Gardez votre phrase** : vous la collez au [cas 2](cas2-maquette.md).
