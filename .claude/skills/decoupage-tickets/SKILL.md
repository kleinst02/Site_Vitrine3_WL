---
name: decoupage-tickets
description: Découpe une feuille de route en tickets avec dépendances et critères d'acceptation, dans .tasks/. À utiliser pour un chantier trop gros pour une seule pull request.
---

# Découpage en tickets

But : des lots indépendants, vérifiables et fusionnables un par un. Partir de `.tasks/ROADMAP.md` et créer un fichier `.tasks/T-NNN.md` par ticket :

```
# T-NNN : <titre>
Dépend de : T-xxx (ou aucun)
Objectif : <1-2 phrases>
Critères d'acceptation :
- [ ] <résultat observable ou test>
Hors périmètre : <si utile>
Statut : à faire
```

- Deux tickets menés en parallèle ne touchent pas les mêmes fichiers.
- Un ticket est terminé quand ses critères sont cochés et la revue faite ; mettre alors le statut à jour.
