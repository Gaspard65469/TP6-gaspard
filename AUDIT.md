Secret exposé (.env dans le commit fix) : contient PAIEMENT_API_URL et PAIEMENT_API_KEY en clair dans l'historique -> risque de compromission si publié ->  purge complète de l'historique via git filter-repo, ajout de .env dans .gitignore, création d'un .env.example sans valeur.

Documentation et cadre absents : pas de README.md, CONTRIBUTING.md, LICENSE, ni .gitignore (seulement un fichier brut notes.txt)-> création de ces fichiers de gouvernance.

Historique illisible et identités fragmentées : messages non descriptifs (init, modifs, fix, fix 2, final, final VRAI, taux, ça marche ???), branche morte test-marc (wip), et deux identités pour Marc Durand (marc.durand@perso.example et m.durand@ecole.example) -> adoption de Conventional Commits dans CONTRIBUTING.md, nettoyage des branches.

Conflit non résolu entre nouvelle-tva et arrondi : les deux branches modifient return total * 1.20; dans src/Panier.java (TVA à 5.5 % vs arrondi à 2 décimales sur TVA 20 %)
