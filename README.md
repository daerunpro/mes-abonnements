# Lecteur Gmail · Mes abonnements

Page web qui cherche les reçus d'abonnement dans plusieurs comptes Gmail, puis les fait copier pour les coller dans la page « Mes abonnements » sur Claude, où Claude les analyse.

Adresse : https://daerunpro.github.io/mes-abonnements/

- Tout se passe dans le navigateur. La page lit Gmail en lecture seule (`gmail.readonly`) avec Google Identity Services.
- L'accès Google dure une heure, reste en mémoire et n'est jamais enregistré.
- La page n'envoie rien ailleurs que chez Google.
- Sur l'appareil, elle ne retient que la liste des adresses, la période choisie et l'ID client OAuth.
- L'ID client OAuth n'est pas un secret. Il identifie l'application auprès de Google.

L'installation (projet Google Cloud, API Gmail, utilisateurs test, ID client) est décrite sur la page elle-même au premier lancement.
