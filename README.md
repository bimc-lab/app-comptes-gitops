# app-comptes-gitops
État souhaité d'app-comptes sur OpenShift. Appliqué par Argo CD (jamais par Jenkins).
- overlays/recette : digest mis à jour par Jenkins à chaque release de main.
- overlays/prod    : modifié UNIQUEMENT par PR (même digest que la recette validée + CHANGE_ID), synchronisé à la main après CAB.
Aucun secret dans ce dépôt.
