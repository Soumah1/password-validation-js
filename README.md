# Validation interactive d’un mot de passe

[English](#english) · [GitHub](https://github.com/Soumah1)

**JavaScript · DOM · Expressions régulières**

Le [script de validation](JS_validation_password) affiche les critères au moment où le champ reçoit le focus. Pendant la saisie, chaque critère change d’état indépendamment. L’utilisateur voit ainsi quelle condition reste à satisfaire.

## Comportement attendu

| Saisie fictive | Critères satisfaits |
| --- | --- |
| `abc` | Minuscule |
| `Abc1` | Minuscule, majuscule et chiffre |
| `Abcdefg1` | Les trois précédents et la longueur minimale de huit caractères |

## Vérifier les transitions

Dans une page qui intègre le script, saisir `Abcdefg1`, puis retirer le dernier caractère. Deux indicateurs doivent changer ensemble, celui du chiffre et celui de la longueur. Ajouter ensuite un huitième caractère alphabétique. Seul l’indicateur de longueur doit redevenir valide.

## Intégration

Le champ doit porter l’identifiant `psw`. Le conteneur `message` regroupe les éléments `letter`, `capital`, `number` et `length`. Charger le script après ces éléments et définir les styles des classes `valid` et `invalid`.

Ce projet illustre le retour visuel côté navigateur. Une application réelle doit également vérifier ses règles côté serveur.

## English

**Password feedback in JavaScript**

The [DOM script](JS_validation_password) updates four visual indicators while a user types. Remove the last digit from `Abcdefg1` to trigger both the length and digit checks. This browser-side exercise provides visual feedback. A production system also needs server-side validation.
