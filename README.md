# GoalQuest : matchs des stades

Les matchs joués et à venir dans les stades de l'appli GoalQuest, depuis la saison 2010-11.

- `index.json` : nombre de matchs par stade (`{ "wd-Q…": 123 }`).
- `matchs/<stadeId>.json` : les matchs d'un stade, du plus récent au plus ancien :
  `{ id, date, heure, dom, ext, scoreDom, scoreExt, competition, saison }`
  (`scoreDom` / `scoreExt` valent `null` tant que le match n'est pas joué ; `tab` donne les tirs au but).
  L'`id` d'un match ne change pas d'un import à l'autre.

## Sources

- Résultats et calendriers : [openfootball](https://github.com/openfootball) (football.json, champions-league,
  england, deutschland, espana, italy, europe), dans le domaine public (CC0).
- Coupes avant les saisons couvertes par openfootball : [Wikipédia en anglais](https://en.wikipedia.org)
  (modèles Football box, texte sous licence CC BY-SA ; seuls des faits — dates, équipes, scores, stades — sont repris).
- Finales sur terrain neutre : table de scripts/matchs-txt.mjs.
- Matchs des équipes nationales depuis 2010 : [martj42/international_results](https://github.com/martj42/international_results)
  (domaine public), stade exact des grands tournois d'après Wikipédia, sinon d'après la ville du match.
  Leur id commence par « nat- » et leur saison est l’année.
- Stade de chaque club à la date du match : [Wikidata](https://www.wikidata.org) (CC0).

Fichiers générés par `scripts/generer-matchs.mjs` du dépôt de l'appli.
