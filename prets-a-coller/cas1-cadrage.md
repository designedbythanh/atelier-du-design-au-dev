# Cas 1 · Cadrage : prêt à coller

Fichiers à joindre, à chaque nouvelle conversation :

- [`cabinet.md`](../donnees/cabinet.md)
- [`avis-patients.md`](../donnees/avis-patients.md)
- [`notes-secretariat.md`](../donnees/notes-secretariat.md)

## 1. Le v0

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

Choisissez à deux **un manque grave** pour ce cabinet. Qu'est-ce que Nathalie, la secrétaire, contesterait ? Dites pourquoi : ce « pourquoi » devient votre phrase.

Claude ne retrouve que ce qui est écrit dans les fichiers, et sa liste change d'un lancement à l'autre.

## 3. Le v1

**Nouvelle conversation**, mêmes fichiers. Collez ce texte et remplacez la ligne entre crochets par votre phrase.

```text
Trigger
En tant que responsable produit, je souhaite aider les équipes à comprendre les objectifs business d'un projet et informer sur les pains utilisateurs actuels.

Commands / Instructions
Analyse notre base de connaissance (les documents fournis : avis patients, notes du secrétariat, fiche cabinet). Analyse et identifie les occurrences les plus citées.

Output
Dans un tableau, liste les 10 optimisations possibles avec des niveaux de criticité.

Exigence
N'invente rien. Réponds en 300 mots maximum.

## Ce que l'IA ne peut pas deviner
- [Écrivez votre phrase ici]

Voici nos documents. Fais le cadrage du projet.
```

Exemple de phrase : « Si quelqu'un dans l'équipe craint le projet, dis-le dès le début du cadrage. »

Comparez les deux sorties : qu'est-ce que votre phrase a changé ?
