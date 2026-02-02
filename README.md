APPLICATION EXCEL/VBA POUR LE CALCUL DU SCR VIE SELON SOLVABILITÉ II
CONTEXTE

Ce projet a été réalisé dans le cadre de la Licence 3 Actuariat à l’Institut de Science Financière et d’Assurances. L’objectif était de concevoir une application Excel/VBA permettant de calculer le Solvency Capital Requirement (SCR) selon la formule standard de Solvabilité II appliquée à l’assurance vie.

Le projet s’inscrit dans une démarche pédagogique visant à renforcer les compétences en modélisation actuarielle, développement VBA et gestion des risques.

OBJECTIFS DE L’APPLICATION

Permettre la saisie des valeurs des SCR par module de risque.

Offrir une interface pour modifier la matrice de corrélation entre les risques.

Calculer automatiquement le SCR total vie selon la formule standard.

Afficher le résultat de manière claire et interactive.

FONCTIONNALITÉS PRINCIPALES

Formulaire principal pour saisir les SCR par module et lancer le calcul.

Formulaire secondaire pour modifier la matrice triangulaire inférieure de corrélation (28 coefficients).

Calcul dynamique du SCR total en tenant compte des interdépendances entre modules.

Gestion des erreurs de saisie et validation des données.

Affichage clair du résultat via un label interactif.

MÉTHODOLOGIE

Saisie triangulaire inférieure pour réduire le nombre de champs à remplir tout en conservant l’intégrité de la matrice symétrique.

Initialisation par défaut de la matrice de corrélation (1 sur la diagonale, 0.25 ailleurs) conforme aux hypothèses standards simplifiées de Solvabilité II.

Structure du code modulaire pour faciliter l’extension et la maintenance.

Cas pratiques illustratifs pour démontrer la validité et la flexibilité de l’application.

COMPÉTENCES DÉVELOPPÉES

Programmation VBA avancée et développement d’interfaces utilisateur (UserForms).

Modélisation actuarielle et calcul du SCR selon Solvabilité II.

Structuration de projet technique et gestion de matrices de corrélation.

Vérification et validation de données complexes.

Capacité à appliquer des outils informatiques à des problématiques actuarielles.

FICHIERS INCLUS

Rapport complet : explication détaillée du projet et des choix méthodologiques.

Fichier Excel (.xlsm) : application fonctionnelle pour calcul du SCR.

Code VBA exporté : modules et formulaires du projet.

REMERCIEMENTS

Nous remercions notre enseignant, M. Aurélien Couloumy, pour son encadrement et sa disponibilité tout au long du projet, permettant de consolider nos compétences en actuariat et développement VBA.
