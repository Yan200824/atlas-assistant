ATLAS PWA — VERSION DE DÉMARRAGE

Contenu :
- index.html : interface mobile
- app.js : interactions locales et notes locales
- manifest.webmanifest : configuration PWA
- sw.js : cache hors ligne de l'interface
- icon.svg : icône

IMPORTANT : cette version est un prototype local. Elle ne contient PAS de connexion OpenAI et ne prétend pas être un agent IA complet. La clé API ne doit jamais être placée dans app.js ou dans le navigateur. Pour connecter OpenAI, il faut un petit serveur HTTPS qui conserve la clé secrète et appelle l'API. L'API OpenAI est facturée séparément de ChatGPT et peut ne pas être utilisable à 0 FCFA sans crédits promotionnels actifs.

INSTALLATION :
1. Héberger le dossier complet sur un hébergement HTTPS compatible fichiers statiques.
2. Ouvrir l'URL dans Chrome sur Android.
3. Menu ⋮ > Ajouter à l'écran d'accueil / Installer l'application.
4. Ouvrir ATLAS depuis l'icône. Après le premier chargement, l'interface est mise en cache.

La reconnaissance vocale dépend du navigateur et peut nécessiter Internet. Le cache PWA ne rend pas l'IA OpenAI disponible hors ligne.
