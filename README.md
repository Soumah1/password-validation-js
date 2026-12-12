# Validation interactive d’un mot de passe

**JavaScript · DOM · Expressions régulières**

Le [script de validation](JS_validation_password) affiche les critères au moment où le champ reçoit le focus. Pendant la saisie, chaque critère change d’état indépendamment. L’utilisateur voit ainsi quelle condition reste à satisfaire.

## Comportement attendu

| Saisie fictive | Critères satisfaits |
| --- | --- |
| `abc` | Minuscule |
| `Abc1` | Minuscule, majuscule et chiffre |
| `Abcdefg1` | Les trois précédents et la longueur minimale de huit caractères |

## Intégration

Le champ doit porter l’identifiant `psw`. Le conteneur `message` regroupe les éléments `letter`, `capital`, `number` et `length`. Charger le script après ces éléments et définir les styles des classes `valid` et `invalid`.

Ce projet illustre le retour visuel côté navigateur. Une application réelle doit également vérifier ses règles côté serveur.
