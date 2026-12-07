# Atelier « Du design au dev » — le kit

AI Discipline · Bayonne · décembre 2026

Tout ce qu'il faut pour les 3 cas pratiques. Le cas est fictif : **Cabinet Les Allées**, un cabinet paramédical de Bayonne (4 praticiens, une secrétaire à mi-temps). N'utilisez pas de données confidentielles.

## Le cas

> Un cabinet paramédical veut une prise de RDV en ligne : choix du praticien, du motif, des créneaux, réservation par le patient.

## Comment faire

1. Téléchargez le kit : [ZIP](https://github.com/designedbythanh/atelier-du-design-au-dev/archive/refs/heads/main.zip). Décompressez-le.
2. Ouvrez la page « prêt à coller » du cas. Tout y est, dans l'ordre.
3. Copiez le texte dans Claude. La page vous dit s'il faut une nouvelle conversation ou rester dans la même. **Joignez les fichiers indiqués** (bouton « + » ou glisser-déposer), envoyez.

| Cas | Pendant l'atelier | Prêt à coller | Fichiers à joindre |
|---|---|---|---|
| 1 · Cadrage | En binôme, 15 min | [**Ouvrir le cas 1**](prets-a-coller/cas1-cadrage.md) | [`cabinet.md`](donnees/cabinet.md), [`avis-patients.md`](donnees/avis-patients.md), [`notes-secretariat.md`](donnees/notes-secretariat.md) |
| 2 · Maquette | En binôme, 20 min | [**Ouvrir le cas 2**](prets-a-coller/cas2-maquette.md) | v0 : [`cas2-idee-de-depart.md`](entrees/cas2-idee-de-depart.md). v1 : le même fichier + [`cas2-cadrage.md`](entrees/cas2-cadrage.md) |
| 3 · Prétest persona | En binôme, 10 min | [**Ouvrir le cas 3**](prets-a-coller/cas3-persona.md) | Rien si vous restez dans la conversation de votre maquette v1. Sinon : [`cas3-maquette.html`](entrees/cas3-maquette.html) |

## La boucle

**Claude cherche ce qui manque. Vous choisissez ce qui compte. La maquette montre la différence.**

1. **Cas 1.** Claude fait le cadrage, puis relit les fichiers et liste ce qu'il a oublié.
2. Vous choisissez un point grave et vous l'écrivez en **une phrase**.
3. **Cas 2.** Vous créez une maquette v0 avec l'idée de départ seule.
4. Vous créez une maquette v1 dans une nouvelle conversation, avec le cadrage du kit et votre phrase.
5. Vous comparez les deux maquettes.
6. **Cas 3.** Claude joue Fatima, qui prend les RDV de sa mère, et essaie votre maquette v1. Vous choisissez un blocage, Claude le corrige.

Le cadrage du cas 2 est déjà prêt dans le kit : pas besoin de rédiger le vôtre. Les skills de départ, seuls, sont dans [`skills-v0/`](skills-v0/).

La maquette du cas 3 : téléchargez `cas3-maquette.html` (bouton « Download raw file ») et ouvrez-la dans votre navigateur.

## Comment juger la sortie

La réponse n'est pas dans l'IA, elle est dans les fichiers du kit. Comparez la sortie avec eux.

| Cas | À comparer avec | Questions |
|---|---|---|
| 1 · Cadrage | [`donnees/notes-secretariat.md`](donnees/notes-secretariat.md) | Ce que Nathalie dit et que la sortie ne dit pas, c'est un manque : le prompt de l'étape 2 vous aide à le trouver. Lequel est grave pour ce cabinet ? Chaque affirmation se rattache-t-elle à un avis ou à une note ? Un chiffre sans source est inventé. Est-ce un problème posé, ou déjà une liste de solutions ? |
| 2 · Maquette | [`entrees/cas2-cadrage.md`](entrees/cas2-cadrage.md) | Où est votre point grave à l'écran ? La maquette respecte-t-elle « À ne pas casser », « Contraintes » et « Ce qu'on ne fait pas » ? Essayez de réserver pour un nourrisson : le cadrage dit que ce motif ne se réserve pas en ligne. |
| 3 · Prétest persona | L'avis n° 10 dans [`donnees/avis-patients.md`](donnees/avis-patients.md), et la maquette | Cliquez le parcours de Fatima : le blocage existe-t-il vraiment à l'écran ? Qu'est-ce que Claude a supposé sur elle ? Que faudrait-il vérifier avec de vraies personnes ? |

## Écrire votre propre skill

Votre phrase du cas 1 ne vaut que pour ce cabinet. Pour en faire un skill, écrivez la règle que vous garderiez sur un autre projet. Par exemple : « Avant de dessiner, demande-moi le point le plus grave du cadrage. Montre-le dès le premier écran. »

Puis partez du [template d'une page](template/skill-template.md).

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

D'autres skills de Thanh (cadrage, idéation, handoff) et un guide pour installer un skill seront ajoutés ici.

## Licence

Contenu sous [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.fr). Toutes les données (cabinet, praticiens, patients, avis) sont inventées.
