# Fiche individuelle — @hlgval

> Fichier copié de `equipe/_exemple.md` (séquence 0).

## Rôle(s)

Worker

## Ce que j'ai livré

| PR | Titre | Issue fermée |
|---|---|---|
| #5 (mergée) | chore(team): add hlgval as Worker | Refs #2 |

## Les reviews que j'ai faites

| PR relue | Ce que j'ai vérifié / proposé |
|---|---|
| #6 | Inscription CI & Ops (`@Anelka-kolla`) : vérifié les 2 lignes du bloc « Rôle 4 » dans CODEOWNERS, que seule ma ligne était modifiée dans EQUIPE.md (sans chevrons `< >`), et la cohérence de `Refs #2`. Rien à changer sur le fond. |

## Une difficulté rencontrée et comment je l'ai résolue

Séquence 0 : ma commande `sed` utilisait une variable shell `$PLACEHOLDER` jamais définie dans ce terminal, donc l'expression régulière était vide → erreur « no previous regular expression », sans rien modifier. J'ai vérifié la réalité du dépôt avec un grep avant de réécrire la commande en dur.

Ce que je retiens : un nom de placeholder ne se devine pas, il se lit dans le dépôt ; et une commande générique qui dépend d'une variable doit la vérifier avant de tourner.

## Ce que j'ai appris d'un autre rôle

À compléter en séquence 1.

## Score `./scripts/check.sh worker` en fin d'atelier

```text
(à coller après la séquence 1)
```
