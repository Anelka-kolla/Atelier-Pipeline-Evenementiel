# Fiche individuelle — @Anelka-kolla

> Anelka MAPA KOLLA, ING 2 RS3.

## Rôle(s)

CI & Ops : pipeline GitHub Actions (`.github/workflows/`), supervision Prometheus et Grafana (`observability/`).

## Ce que j'ai livré

| PR | Titre | Issue fermée |
|---|---|---|
| (à venir) | chore(team): add Anelka-kolla as CI & Ops | Refs #2 |

Hors PR (rôle CI & Ops, séquence 0) : création du dépôt d'équipe à partir du modèle, invitation des collaborateurs, protection de la branche `main` (PR obligatoire, 1 approbation, check `hygiene`), création de l'issue d'équipe #2.

## Les reviews que j'ai faites

| PR relue | Ce que j'ai vérifié / proposé |
|---|---|
| #1 | Inscription API : vérifié le login dans EQUIPE.md et sur /api/ dans CODEOWNERS, la fiche, aucune ligne supprimée ; signalé le placeholder @LOGIN_API oublié qui faisait échouer hygiene. |

## Une difficulté rencontrée et comment je l'ai résolue

La protection de `main` échouait avec « Resource not accessible by integration » : le jeton automatique du Codespace n'a pas les droits admin. Résolu avec `unset GITHUB_TOKEN` puis `gh auth login` sur mon propre compte.
Une PR a été ouverte avant l'issue d'équipe et a pris le numéro #1 : l'issue « Constituer l'équipe » est donc la #2, et les PR d'inscription utilisent `Refs #2` (accepté par le workflow pr-hygiene).

## Ce que j'ai appris d'un autre rôle

(à compléter)

## Score `./scripts/check.sh ops` en fin d'atelier

```text
(collez la sortie ici)
```
