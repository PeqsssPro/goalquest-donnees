# GoalQuest : matchs des stades

Les matchs joués et à venir dans les stades de l'appli GoalQuest, depuis la saison 2010-11.

- `index.json` : nombre de matchs par stade (`{ "wd-Q…": 123 }`).
- `matchs/<stadeId>.json` : les matchs d'un stade, du plus récent au plus ancien :
  `{ id, date, heure, dom, ext, scoreDom, scoreExt, competition, saison }`
  (`scoreDom` / `scoreExt` valent `null` tant que le match n'est pas joué ; `tab` donne les tirs au but).
  L'`id` d'un match ne change pas d'un import à l'autre.

## Sources

- Résultats et calendriers : [openfootball/football.json](https://github.com/openfootball/football.json),
  dans le domaine public (CC0).
- Stade de chaque club à la date du match : [Wikidata](https://www.wikidata.org) (CC0).

Fichiers générés par `scripts/generer-matchs.mjs` du dépôt de l'appli.
