# Atelier « Du design au dev » — le kit

AI Discipline · Bayonne · novembre 2026

Tout ce qu'il faut pour les 3 cas pratiques. Le cas est fictif : **Cabinet Les Allées**, un cabinet paramédical de Bayonne (4 praticiens, une secrétaire à mi-temps). N'utilisez pas de données confidentielles.

## Le cas

> Un cabinet paramédical veut une prise de RDV en ligne : choix du praticien, du motif, des créneaux, réservation par le patient.

## Comment utiliser un skill

1. Ouvrez une nouvelle conversation dans Claude.
2. Collez le contenu du skill au début du message.
3. Joignez les fichiers d'entrée du cas (bouton « + » ou glisser-déposer).
4. Lancez.

## Le déroulé (15 min par cas, en binôme designer + dev/PM)

1. Lancez le v0 et notez ce qui ne colle pas au cabinet (4 min).
2. Écrivez le v1, puis relancez (5 min).
3. Partagez avec une autre paire (4 min).

Au cas 1, une étape s'ajoute entre le v0 et le v1 : [Claude cherche les manques, vous décidez](#cas-1--claude-cherche-les-manques-vous-décidez).

À rendre : un skill v1 + une sortie avant / après.

Chaque cas part de ses propres entrées : pas besoin d'avoir fini le précédent.

| Cas | Skill v0 | Entrées à joindre |
|---|---|---|
| 1 · Cadrage | [`skills-v0/cas1-cadrage.md`](skills-v0/cas1-cadrage.md) | [`donnees/cabinet.md`](donnees/cabinet.md), [`donnees/avis-patients.md`](donnees/avis-patients.md), [`donnees/notes-secretariat.md`](donnees/notes-secretariat.md) |
| 2 · Idéation | [`skills-v0/cas2-ideation.md`](skills-v0/cas2-ideation.md) | [`entrees/cas2-cadrage.md`](entrees/cas2-cadrage.md), [`entrees/cas2-idee-de-depart.md`](entrees/cas2-idee-de-depart.md) |
| 3 · Handoff | [`skills-v0/cas3-handoff.md`](skills-v0/cas3-handoff.md) | [`entrees/cas3-concept-retenu.md`](entrees/cas3-concept-retenu.md), [`entrees/cas3-prototype.html`](entrees/cas3-prototype.html), [`entrees/cas2-cadrage.md`](entrees/cas2-cadrage.md) |

Le prototype du cas 3 : téléchargez `cas3-prototype.html` (bouton « Download raw file ») et ouvrez-le dans votre navigateur.

## Cas 1 : Claude cherche les manques, vous décidez

Pas besoin de lire les trois fichiers en détail : Claude les relit et vous apporte les phrases utiles. Ce qui est grave pour le cabinet, c'est vous qui le dites.

1. Après la sortie du v0, **dans la même conversation**, envoyez ce prompt :

```text
Relis les fichiers joints un par un et compare-les à ta réponse. Qu'est-ce qui manque, ou que ta réponse déforme ?
Regroupe les points par personne concernée. Pour chacun, cite la phrase exacte et le fichier.
Ne classe pas par importance et ne propose pas de solution : c'est nous qui décidons.
S'il ne manque rien, dis-le. Réponds en 200 mots maximum.
```

2. Lisez la liste à deux. Choisissez **un ou deux manques graves** pour ce cabinet. Aidez-vous de cette question : qu'est-ce que Nathalie, la secrétaire, contesterait ?
3. Dites pourquoi c'est grave. Ce « pourquoi » devient une ligne de votre v1. Par exemple : « Si quelqu'un dans l'équipe craint le projet, dis-le dès le début du cadrage. »
4. Lancez le v1 dans **une nouvelle conversation**, avec les mêmes fichiers.

Deux limites :

- Claude ne retrouve que ce qui est écrit dans les fichiers. Ce qu'une équipe sait sans l'avoir écrit, il ne peut pas le retrouver.
- Sa liste change d'un lancement à l'autre. Si un point vous surprend, cherchez la phrase citée dans le fichier.

## Comment juger la sortie

La réponse n'est pas dans l'IA, elle est dans les fichiers du kit. Comparez la sortie avec eux.

| Cas | À comparer avec | Questions |
|---|---|---|
| 1 · Cadrage | [`donnees/notes-secretariat.md`](donnees/notes-secretariat.md) | Ce que Nathalie dit et que la sortie ne dit pas, c'est un manque : le prompt ci-dessus vous aide à le trouver. Chaque affirmation se rattache-t-elle à un avis ou à une note ? Un chiffre sans source est inventé. Est-ce un problème posé, ou déjà une liste de solutions ? |
| 2 · Idéation | [`entrees/cas2-cadrage.md`](entrees/cas2-cadrage.md) | Le cadrage sert de grille : chaque idée passe par « À ne pas casser », « Contraintes » et « Ce qu'on ne fait pas ». Une idée qui en viole une ligne tombe. Pour les autres : qui y perd, parmi les profils de « Pour qui » ? Peut-on la tester lundi, sans développement ? |
| 3 · Handoff | [`entrees/cas3-prototype.html`](entrees/cas3-prototype.html) | Le dev ouvre le prototype dans son navigateur et clique le parcours. Avec ce document seul, pourrait-il coder demain sans revenir vers le designer ? |

## Écrire votre v1

Partez du [template d'une page](template/skill-template.md).

| Ce qu'on y met | Ce qu'on enlève |
|---|---|
| Le contexte que l'IA ne peut pas deviner | « En tant que designer senior… » |
| Vos critères de qualité | Les étapes « comment réfléchir » |
| Les erreurs que vous avez déjà vécues | Les quantités arbitraires (« 10 idées ») |
| Le format utile pour la personne suivante | Les templates rigides |
| « N'invente rien : signale ce qui manque » | |

## Demain, avec votre projet

Le skill, c'est votre façon de travailler. Le cadrage, c'est le projet. Quand vous changez de projet, vous gardez le skill et vous changez le cadrage.

Vous avez sans doute déjà ce cadrage sous un autre nom : brief, PRD, page Notion. Pour le compléter, répondez aux [5 questions du template de cadrage](template/cadrage-template.md), puis joignez-le à vos conversations. Le format importe peu. Gardez-le court et à jour.

## Après l'atelier

Les v1 de Thanh pour les 3 cas et un guide pour installer un skill seront ajoutés ici.

## Licence

Contenu sous [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.fr). Toutes les données (cabinet, praticiens, patients, avis) sont inventées.
