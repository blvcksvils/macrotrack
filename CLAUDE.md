# MacroTrack (« The Ascend Standard »)

Application web installable (PWA) de suivi des macros, tout le code est dans un seul fichier : `index.html`.
Fichiers du dépôt : `index.html`, `sw.js`, `manifest.json`.
Version en ligne : https://blvcksvils.github.io/macrotrack/ (GitHub Pages).

## Langue et ton
- Répondre en français, en tutoyant (à Tahiti tout le monde se tutoie).
- Fuseau horaire de l'utilisateur : Pacific/Tahiti.
- Pour tous les textes écrits à sa place (messages, bilans pour le coach) : langage courant mais correct, jamais d'argot ni de mots trop familiers.
- Le bilan hebdomadaire est envoyé au coach Alex le jeudi : chiffres généraux et arrondis, texte qui se lit comme écrit à la main.

## Façon de travailler
- Ne rien changer qui n'a pas été demandé.
- Après chaque modification de `index.html`, incrémenter la balise `<meta name="app-build" content="AAAAMMJJ-HHMM">`.
- Tester dans un navigateur (Playwright, émulation iPhone 14) avant de livrer.
- Ne pas annoncer que les tests passent : signaler seulement un problème ou une limite.
- Publier directement sur la branche principale (`main`) une fois les tests faits : la version en ligne se met à jour aussitôt. Un commit par modification, avec un message clair en français, pour pouvoir annuler un changement précis (`git revert`). Ne jamais réécrire l'historique (pas de `push --force`).
- Avant de modifier, partir de la dernière version du dépôt.
