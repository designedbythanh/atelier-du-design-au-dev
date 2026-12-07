# Atelier « Du design au dev » — le kit

AI Discipline · Bayonne · novembre 2026

Tout ce qu'il faut pour les 3 cas pratiques. Le cas est fictif : **Cabinet Les Allées**, un cabinet paramédical de Bayonne (4 praticiens, une secrétaire à mi-temps). N'utilisez pas de données confidentielles.

## Le cas

> Un cabinet paramédical veut une prise de RDV en ligne : choix du praticien, du motif, des créneaux, réservation par le patient.

## Comment faire

1. Téléchargez le kit : [ZIP](https://github.com/designedbythanh/atelier-du-design-au-dev/archive/refs/heads/main.zip). Décompressez-le.
2. Ouvrez la page « prêt à coller » du cas. Tout y est, dans l'ordre.
3. Copiez le texte dans une nouvelle conversation Claude, **joignez les fichiers** (bouton « + » ou glisser-déposer), envoyez.

| Cas | Pendant l'atelier | Prêt à coller | Fichiers à joindre |
|---|---|---|---|
| 1 · Cadrage | En binôme | [**Ouvrir le cas 1**](prets-a-coller/cas1-cadrage.md) | [`cabinet.md`](donnees/cabinet.md), [`avis-patients.md`](donnees/avis-patients.md), [`notes-secretariat.md`](donnees/notes-secretariat.md) |
| 2 · Idéation | Démo, ou en binôme s'il reste du temps | [**Ouvrir le cas 2**](prets-a-coller/cas2-ideation.md) | [`cas2-cadrage.md`](entrees/cas2-cadrage.md), [`cas2-idee-de-depart.md`](entrees/cas2-idee-de-depart.md) |
| 3 · Handoff | En binôme | [**Ouvrir le cas 3**](prets-a-coller/cas3-handoff.md) | [`cas3-concept-retenu.md`](entrees/cas3-concept-retenu.md), [`cas3-prototype.html`](entrees/cas3-prototype.html), [`cas2-cadrage.md`](entrees/cas2-cadrage.md) |

## La boucle

**Je lance, je vois ce qui manque, je l'écris une fois.**

1. Lancez le v0 : le skill tel quel.
2. Cherchez ce qui manque.
3. Écrivez **une phrase** dans le v1, puis relancez dans une nouvelle conversation. Plus de temps ? Ajoutez-en une deuxième.
4. Comparez les deux sorties.

Chaque cas part de ses propres fichiers : pas besoin d'avoir fini le précédent. Les skills v0 seuls sont dans [`skills-v0/`](skills-v0/).

Le prototype du cas 3 : téléchargez `cas3-prototype.html` (bouton « Download raw file ») et ouvrez-le dans votre navigateur.

## Comment juger la sortie

La réponse n'est pas dans l'IA, elle est dans les fichiers du kit. Comparez la sortie avec eux.

| Cas | À comparer avec | Questions |
|---|---|---|
| 1 · Cadrage | [`donnees/notes-secretariat.md`](donnees/notes-secretariat.md) | Ce que Nathalie dit et que la sortie ne dit pas, c'est un manque : le prompt de l'étape 2 vous aide à le trouver. Chaque affirmation se rattache-t-elle à un avis ou à une note ? Un chiffre sans source est inventé. Est-ce un problème posé, ou déjà une liste de solutions ? |
| 2 · Idéation | [`entrees/cas2-cadrage.md`](entrees/cas2-cadrage.md) | Le cadrage sert de grille : chaque idée passe par « À ne pas casser », « Contraintes » et « Ce qu'on ne fait pas ». Une idée qui en viole une ligne tombe. Pour les autres : qui y perd, parmi les profils de « Pour qui » ? Peut-on la tester lundi, sans développement ? |
| 3 · Handoff | [`entrees/cas3-prototype.html`](entrees/cas3-prototype.html) | Le dev ouvre le prototype dans son navigateur et clique le parcours. Avec ce document seul, pourrait-il coder demain sans revenir vers le designer ? |

## Écrire votre propre skill

Pendant l'atelier, une phrase suffit. Pour votre propre skill, partez du [template d'une page](template/skill-template.md).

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
