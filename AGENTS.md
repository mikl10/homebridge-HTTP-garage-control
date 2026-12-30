# Porte de garage pour Homebridge : guide de reprise

Entrée pour tout assistant (Claude, Grok, Codex, Gemini…) ou toute personne qui reprend le projet.

Copie du plugin `krebbi/homebridge-garage-control`. Seuls `package.json` et `README.md` ont été changés ici (nom, auteur, adresses). Le code est celui d'origine : `index.js` (tout le plugin, requêtes HTTP avec `axios`) et `config.schema.json` (formulaire de réglage dans Homebridge).

## Règles
- Répondre en **français**, court et concret. La personne qui demande n'est pas développeuse.
- **Dépôt public** : aucune adresse, aucun code d'accès ni mot de passe. Les adresses d'ouverture et de fermeture vont dans la configuration de Homebridge, jamais ici.
- Le plugin commande une vraie porte : ne jamais appeler les adresses d'ouverture ou de fermeture pendant un essai sans l'accord de l'utilisateur. Tester avec un faux serveur.
- Garder la licence et la mention de l'auteur d'origine.
- La branche principale s'appelle `latest`.

## À savoir
Le nom ne concorde pas partout : le README demande `"platform": "HTTP-homebridge-garage-control"`, mais `index.js` et `config.schema.json` déclarent `homebridge-garage-control`. Et la commande d'installation du README installe le plugin d'origine, pas cette copie. À éclaircir avec l'utilisateur avant de renommer quoi que ce soit : cela casserait une configuration existante.

Il n'y a pas de tests.
