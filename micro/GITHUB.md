# Bot de pratique sans PC (préparé le 2026-12-24, éteint)

Même bot, argent fictif, aucune clé. `.github/workflows/micro-paper.yml` le lance toutes les 30 minutes en semaine.

Mise en marche : fusionner dans `main` ; désactiver la tâche Windows `TradeMarketMicroPaper` ; pousser `paper_state.json`, `paper_micro.csv` et `micro_paper.log` du PC sur une branche `micro-etat` (ces 3 fichiers seulement) ; créer la variable `MICRO_NUAGE` = `oui`.
Ce dépôt est public : le solde fictif et les achats fictifs seront visibles.

Retour en arrière : effacer la variable, recopier les 3 fichiers sur le PC, réactiver la tâche.
