# Portfolio — Emilien Brando

Site personnel : développeur full stack en BUT Informatique, à la recherche d'une alternance de 2 ans sur la Côte d'Azur.
En ligne : https://emilien-brando.github.io

## Sécurité

Le site est une page statique unique, hébergée sur GitHub Pages : pas de serveur applicatif, pas de base de données, pas de formulaire, pas de cookie.

- **Aucune ressource tierce** : polices, images et CV sont intégrés au fichier. La page ne contacte aucun autre domaine (pas de Google Fonts, pas de CDN, pas de traceur).
- **Content Security Policy** dans la page (`default-src 'none'`, `connect-src 'none'`, `form-action 'none'`, `base-uri 'none'`, `object-src 'none'`) ; les scripts sont autorisés uniquement par empreinte SHA-256.
- **Referrer-Policy** : `no-referrer`.
- **HTTPS** imposé par GitHub Pages.
- **Divulgation responsable** : `/.well-known/security.txt` (RFC 9116).
- **Données personnelles minimales** : ni téléphone ni âge.

Limites connues : GitHub Pages ne permet pas de définir ses propres en-têtes HTTP (pas de HSTS ni de `frame-ancestors` côté serveur), et le moteur de rendu des composants impose `'unsafe-eval'` dans la CSP.
