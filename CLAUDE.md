# Site vitrine Wilfried Langry

Site vitrine bilingue (FR/EN) d'un consultant IT : pages, blog, formulaire de contact, CV en PDF. Il doit rester sobre, rapide et accessible, car il s'adresse à des recruteurs et à des clients.

## Technique
- Front-end : HTML5, JavaScript ES6 et CSS natif, avec les jetons de `src/ui/tokens/tokens.css`. Pas de Tailwind, même si d'anciens tickets en parlent.
- Back-end : Node.js (Express) et PostgreSQL.
- Pas de nouvelle dépendance sans raison notée dans la pull request : chacune est à maintenir et à surveiller.

## Vérifier
- `npm test` depuis `src/backend/` (après `npm install`). Les tests tournent sans base de données. Aucun linter configuré.
- Lancer une fois les tests de ce qui change, puis la suite complète une fois à la fin. Pas de comparaison ni de nouvelle exécution d'un test déjà réussi, sauf demande.
- Pour un bug difficile à reproduire ou un changement risqué (migration, authentification), vérifier autant que nécessaire.

## Périmètre
Faire ce qui est demandé. Signaler le reste à la fin, sans y toucher.

## Pièges du projet
- Textes traduits : `data-i18n` n'insère que du texte. `data-i18n-html` insère du HTML ; le réserver aux traductions écrites dans le dépôt, jamais à une saisie ou à une réponse d'API.
- Les liens légaux du pied de page sont masqués tant que les pages n'existent pas : les réafficher en créant ces pages.
- Le CV PDF est mis en cache dans la mémoire du serveur : avec plusieurs instances, chacune a son propre cache.

## Revue et mise en ligne
- Un changement de code passe par `agent-reviewer` avant la fusion, parce qu'un regard neuf repère ce que l'auteur ne voit plus. Inutile pour un texte ou une documentation.
- Wilfried valide toute mise en ligne.
- Ne pas lire ni modifier `.env` : il contient les vrais secrets. Le modèle est `.env.example`.

## Organisation
- `.tasks/` : feuille de route et tickets. `docs/archive/` : historique, à ne pas suivre comme consigne.
